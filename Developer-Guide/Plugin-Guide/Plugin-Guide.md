Guide to plugins... work in progress...

<a name="world-plugins" />
## World Process Plugins
The world process can load plugins for easy integration of new features. Plugins have full access to the world capture img, recent pupil positions, recent gaze positions, and user input. You can create new interface elements and even new OpenGL windows.

At the time of writing these functions where implemented using the plug-in structure.
* Calibration Routines
* Recording
* Gaze Point Visualization
* Calibration Result Visualization
* Realtime Streaming of Pupil and Gaze using [0MQ][0mq]
* Marker Detector

### Make Your Own Plugin
Want to make your own plugin? Check the [[Plugin Writing Guide]].