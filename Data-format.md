Every time you click record in Pupil's capture software, it outputs the world video stream and the pupil positions in two different files:

* `world.avi` Video stream of the world view
* `timestamps.npy` 1d array of timestamps for each world video frame.
* `gaze_positions.npy` 2d array of gaze positions.
* `info.csv` a file with meta data
* additionally a few more files may be saved. More on this later.

These files are stored in a newly created folder inside `your_pupil_folder/recordings/your_recording_name/ XXX` where `XXX` is an incrementing number. It will never overwrite previous recordings!

## World Video Stream
A DIVX compressed video stream of the world view in a .avi container. The video is compressed using ffmpeg's default settings. It gives a good balance between image quality and files size. It plays on most platforms. The frame rate of this file is set to your capture frame rate. This depends on the camera you use.

OpenCV has a capture module that can be used to extract still frames from the video:
```python
import cv2
capture = cv2.VideoCapture("absolute_path_to_video/world.avi")
status, img1 = capture.read() # extract the first frame
status, img2 = capture.read() # second frame...
```

## Coordinate Systems
For `v0.3.6` and above, we updated to a normalized coordinate system. In previous versions of Pupil, what we called the “normalized” coordinate system put the origin - `0,0` - at the center of the image and `1,1` at the top right corner of the image. 

We’re trying to reduce the number of coordinate systems used between different representations of images. From now on we only use two coordinate systems.
* Normalized Space

  Origin at the bottom left and `1,1` at the top right. This is the OpenGL convention and what we find to be an intuitive representation. This is the coordinate system we use most in Pupil. Vectors in this coordinate system are specified by a norm prefix or suffix in their variable name.

* Image Coordinate System

  In some rare cases we use the image coordinate system. This is mainly for pixel access of the image arrays. Here one unit is a pixel and the origin is the top left and the bottom right is the maximum x,y.

Simple player scripts are updated to work with new normalized coordinate system. Don’t worry, recordings made with the legacy coordinate system will still work. We simply check the version in the `info.csv` file and then use the appropriate method for the version with which the capture was made.

## Gaze Positions
`gaze_positions.npy` This file is a `numpy` file format. Coordinates of the pupil center in the eye video are called the **pupil position**, that has x,y coordinates normalized as described in the coordinate system above. 

The **pupil position** get mapped into the world space and thus becomes the **gaze position**.  This is the current center of the subject visual attention -- or what you're looking at in the world. We store the gaze positions along with some additional information in a numpy array.

| gaze x | gaze y | pupil x | pupil y | timestamp | confidence |
| --- | --- | --- | --- | --- | --- |

`gaze x` & `gaze y` are floating point numbers. Normalized following the Image Coordinate System convention, defined above.  These coordinates are already mapped into the world space. This means that they will show you what you were looking at (or what your subject was looking at).

`pupil x` & `pupil_y` are floating point numbers. Normalized following the Image Coordinate System convention. Pupil positions indicate the detected position of the pupil in the space of the eye video feed!

`timestamp` is the time when the Eye Camera image is received by Pupil_Capture. It is derived from CLOCK_MONOTONIC on Linux and MacOS.  This number is the time in seconds (floating point) since the epoch. Using this information together with the World Video timestamps we can correlate both data streams.

`confidence` a measure from 0 to 1 on how confident the detector is about accuracy of the pupil detection result.

## Looking at the data
You can read and inspect `pupil_positions.npy` with a couple lines of python code:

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

We find numpy to be extremely robust and convenient. But, if you want to get data out of the numpy file and preserve the data structure, you can use [numpy's `savetxt` function](http://docs.scipy.org/doc/numpy/reference/generated/numpy.savetxt.html).  There are lots of options on how numbers are formatted. Simple example below.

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

## Pupil Server
Using Pupil Server you can easily send stream data over the network.  For an introduction on how to use Pupil server go to [Pupil Capture](Pupil-capture#wiki-pupil-server). 

### Message Format for Pupil Server 
Messages from pupil server are broadcast as simple strings with newline delimiters.  This formatting happens in pupil_server.  See these lines of code as reference.  A raw message sent from Pupil server would look like this:

```
Pupil
confidence:0.695435635564
norm_gaze:(-0.23400470399355955, 0.23847916737192332)
apparent_pupil_size:41.609413147
norm_pupil:(0.76884605884552, 0.35504735310872393)
timestamp:1389761135.56
```

In this example string we **did not** exclude `timestamp`, `norm_pupil`, `confidence`, and `apparent_pupil_size` in the exclude list.   

### Filtering messages broadcast by Pupil Server
Filtering the message that pupil server is broadcasting is very easy!  All you have to do is modify the exclude_list in the [pupil server plugin](https://github.com/pupil-labs/pupil/blob/master/pupil_src/capture/pupil_server.py#L29).  If you want only the normalized gaze coordinates, and nothing else, to be broadcast by pupil server, then just add to the list of things to be excluded.  Example code snippet below.

```python
self.exclude_list = ['ellipse','pos_in_roi','major','minor','axes','angle','center', 'timestamp', 'norm_pupil', 'confidence','apparent_pupil_size']
```