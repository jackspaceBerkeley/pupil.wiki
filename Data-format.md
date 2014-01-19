Every time you click record in Pupil's capture software, it outputs the world video stream and the pupil positions in two different files:

* world.avi Video stream of the world view
* timestamps.npy 1d array of timestamps for each world video frame.
* gaze_positions.npy 2d array of gaze positions.
* info.csv a file with meta data
* additionally a few more files may be saved. More on this later.

These files are stored in a newly created folder inside `your_pupil_folder/recordings/your_recording_name/ XXX` where `XXX` is an incrementing number. It will never overwrite previous recordings!

## World Video Stream
A DIVX compressed video stream of the world view in a .avi container. The video is compressed using ffmpeg's default settings. It gives a good balance between image quality and files size. It plays on most plattforms. The frame rate of this file is set to your capture frame rate. This depends on the camera you use.

OpenCV has a capture module that can be used to extract still frames from the video:
```python
import cv2
capture = cv2.VideoCapture("absolute_path_to_video/world.avi")
status, img1 = capture.read() # extract the first frame
status, img2 = capture.read() # second frame...
```

## Gaze Positions
gaze_positions.npy This files is a numpy file format. We define the coordinates of the pupil in the eye video as the pupil center point. These positions gets mapped into the world space and thus becomes the gaze point. This is the current center of the subject visual attention, called the gaze point. We store the gaze positions along with some additional information in a numpy array.


| gaze x | gaze y | pupil x | pupil y | timestamp | confidence |
| --- | --- | --- | --- | --- | --- |

`gaze x` & `gaze y` are floating point numbers. Normalized around the video center. These coordinates are already mapped into the world space. This means that they show the thing your subject was looking at.

`pupil x` & `pupil_y` are floating point numbers. Normalized around the video center. They indicate the detected position of the pupil in the eye space!

`timestamp` is the time when the eye-camera image that is received by Pupil_Capture. It is derived from CLOCK_MONOTONIC on Linux on MacOS it is the time in seconds (floating point) since the epoch. Using this information together with the world video timestamps we can correlate both data streams.

`confidence` a measure from 0 to 1 on how confident the detector is about accuracy of the pupil detection result.

## Looking at the data
You can read and inspect pupil_positions.npy with a couple lines of python code:

```python
import numpy as np
positions = np.load("path_to_data_folder/gaze_positions.npy")
number_of_data_points = positions.shape[0]
```
Numpy is row-major. In our case, we have an infinite number of rows with 5 columns (one column for each element of data specified above). In order to examine a moment in time, you could look at a single row. This single row of recorded data includes five items or gaze x, gaze y, pupil x, pupil y, and timestamp.

```python
print positions[10]
# Since we are using numpy you could ask for row 0 and row 1
print positions[0:2]
```
As an example, here is what printing one row of data would look like:

```python
[ -1.20988077e-01  -4.27330183e-01   1.28036785e-01   2.46645525e-01   1.38003136e+09]
```

Numpy also makes it easy to examine your data using slices. So, if you only want to examine specific data points you can do so by slicing off a column of data from the array.

```python
# If we want separate arrays of x or y gaze coordinates.
gaze_x = positions[:,0]
gaze_y = positions[:,1]
# Or if we want gaze_pos as x,y pair and pupil_pos as a separate array we could do this
gaze_pos = positions[:,0:2]
pupil_pos = positions[:,2,4] 
```

We find numpy to be extremely robust and convenient. But, if you want to get data out of the numpy file and while keeping the structure. See numpy documentation on savetxt function here -- lots of options on how numbers are formatted. Simple example below.

```python
# in this example we will dump the entire positions array into a csv file delimited by commas
positions = np.load("path_to_data_folder/gaze_positions.npy")
# make sure to specify the full path where you want to save the file
np.savetxt("/Full/Path/To/Directory/positions.csv", positions, delimiter=",")
# you could also just save gaze_pos (from above example) like so:
np.savetxt("/Full/Path/To/Directory/gaze_pos.csv", gaze_pos, delimiter=",")
```


## Simple Data visualization
Calculate and display the first derivative of gaze y positon using matplotlib:

```python
import matplotlib.pyplot as plt
import numpy as np
list = np.load("path_to_data_folder/gaze_positions.npy")

y = list[:,1]
dy = y.copy()
dy[1:] = y[1:]-y[0:-1]

dy, = plt.plot(dy)
y, = plt.plot(y)

plt.legend([dy,y],["1st derivative gaze y","gaze y position"])
plt.show()
```

## Synchronisation
The Pupil capture software runs multiple processes. The world video feed and the eye video feed run and record at the frame rates set by their capture devices (cameras). This allows us to be more flexible. Instead of locking everything into one frame rate, we can capture every feed at specifically set rates. But this also means that we sometimes record world video frames with multiple gaze positions (higher eye-frame rate) or without any (no pupil detected or lower eye frame rate).

In `calibrate.py` you can find a function that takes world and eye timestamped data and correlates the two. The input data for this function is not in the same format as you will find in the Data dir, you will have to convert first!

```python
def preprocess_data(pupil_pts,ref_pts):
    '''small utility function to deal with timestamped but uncorrelated data
    input must be lists that contain dicts with at least "timestamp" and "norm_pos"
    '''
    cal_data = []

    if len(ref_pts)<=2:
        return cal_data

    cur_ref_pt = ref_pts.pop(0)
    next_ref_pt = ref_pts.pop(0)
    while True:
        matched = []
        while pupil_pts:
            #select all points before the half-way point between current and next ref data sample
            if pupil_pts[0]['timestamp'] <=(cur_ref_pt['timestamp']+next_ref_pt['timestamp'])/2.:
                matched.append(pupil_pts.pop(0))
            else:
                for p_pt in matched:
                    #only use close points
                    if abs(p_pt['timestamp']-cur_ref_pt['timestamp']) <= 1/15.: #assuming 30fps + slack
                        data_pt = p_pt["norm_pupil"][0], p_pt["norm_pupil"][1],cur_ref_pt['norm_pos'][0],cur_ref_pt['norm_pos'][1]
                        cal_data.append(data_pt)
                break
        if ref_pts:
            cur_ref_pt = next_ref_pt
            next_ref_pt = ref_pts.pop(0)
        else:
            break
    return cal_data
```