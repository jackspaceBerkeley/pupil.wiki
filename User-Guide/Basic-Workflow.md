An example workflow for eye tracking with Pupil can be summarized below. [See video][video] for a narrated high resolution walkthrough or click on topics for more detail.

* Plug in cameras
* Put on the Pupil headset
* [Start Pupil Capture software](#start-capture)
* [Focus cameras](#focus-cameras) 
* [Check pupil detection](#pupil-detection) in the Eye window
* [Calibrate](#calibrate)
* [Record](#record)
* [Visualize](#visualize) 

==============
==============

<a name="start-capture" />
## Start Pupil Capture
If you downloaded and unzipped the Pupil Capture bundle, you will see a Pupil icon.  Just double click the Pupil icon and the app and you should see 2 windows – Eye and World. Skim through the notes on Eye and World windows below. 

* Eye - displays a video feed of your eye, camera controls for the eye camera, and controls and visualization for eye tracking algorithms.     
* World - displays a video feed of your field of view (FOV), camera controls for the world, controls for plugins like calibration, recording, streaming, and more.

Still have questions? Read more about the [Pupil Capture environment](Pupil-Capture#environment).

<a name="focus-cameras" />
## Focus Cameras
Ok, this may seem obvious, but you need to focus your the cameras in order to get good eye tracking performance and a good video from the World camera. Good news is that focal settings are saved, so you only have to focus once unless you unplug the Pupil headset.  Here is an overview of the process.
* Eye
  * Disable auto focus
  * Manually focus in Eye window GUI.  
  * If details of the iris (the color part of your eye) clearly, then you're done.
* World
  * Set the focus for the distance at which you will be calibrating
  * You can toggle the auto focus button on/off until the camera focuses itself at your desired depth or focus manually. 
  * We recommend disabling auto focus for calibration.  You can always turn auto focus back on after calibration

<a name="pupil-detection" />
## Check pupil Detection
After focusing, take a look at the Eye window. If the pupil is detected you will see a red circle around the edge of your pupil and a red dot at the center of your pupil.  Try moving your head around a bit while looking at your eye to see that the pupil is robustly detected.  In most cases, it should just work without having to fiddle with any of the controls. But, let's say you're moving around a really bright environment and your pupil is very small or constricted.  Then you might want to change the minimum and maximum threshold for better performance, and maybe even limit the region of interest (ROI) Here are the steps along with a few low resolution .gif files for clarity. 

* Region of Interest
  * Go to the `Display` GUI window
  * From the `Mode` menu select `Region of Interest`
  * Click `Draw_ROI` toggle button
  * Click & drag a rectangle in the Eye window.  Everything outside this window will be ignored by the algorithm. 
* Pupil Min/Max
  * Go to the `Display` GUI window
  * From the `Mode` menu select `Algorithm` - This is used to fine tune the pupil detector algorithm, and to see how it is working
  * Look at the green circle in the bottom left of the eye window.  Red circles are the min and max threshold for pupil detection. 
  * From the `Pupil_Detector` GUI window set `pupil_min` and `pupil_max`.  Make sure the green circle stays within the two red circles

Read more about settings, algorithms, and debugging options in [pupil detection](Pupil-Capture#pupil-detection) 

<a name="calibrate" />
## Calibrate
We have a few different calibration methods -- read more about [calibration here](Pupil-Capture#calibration).




[video]: http://youtu.be/PXo0k7WmGYs