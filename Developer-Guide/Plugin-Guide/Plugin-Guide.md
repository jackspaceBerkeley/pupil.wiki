<a name="world-plugin" />
## World Process Plugins
Pupil Capture's World process can load plugins for easy integration of new features. Plugins have full access to: 
  + World image frame
  + Events
    + pupil positions
    + gaze positions
    + surface events
    + *note* other events can be added to the event queue by other plugins 
  + User input
  + Globally declared variables in the `g_pool`

Plugins can create their own UI elements, and even spawn their own OpenGL windows.

<a name="player-plugin" />
## Pupil Player Plugins
Pupil Player uses an identical plugin structure. Little (often no work) needs to be done to use a Player Plugin in Capture and vice versa. But, it is important to keep in mind that plugins run in Pupil Capture may require more speed for real-time workflows, as opposed to plugins in Pupil Player.

## Make your own plugin
The following general steps are required if you want to make your own plugin and use it within Pupil:
  + Fork the pupil repository (if you haven't done this already) and create a branch for your plugin. Try to make commits granular so that it can be merged easily with the official branch if so desired.
  + Create a new file
    + In `/capture` if your plugin only interacts with Pupil Capture's World process.
    + In `/player` if your plugin only interacts with Pupil Player.
    + In `/shared_modules` if your plugin is used in both `Pupil Capture` and `Pupil Player`
  + Inherit from the `Plugin` class template. You can find the base class along with docs in [plugin.py](https://github.com/pupil-labs/pupil/tree/master/pupil_src/shared_modules/plugin.py). A good example to base your plugin on is [display_recent_gaze.py](https://github.com/pupil-labs/pupil/tree/master/pupil_src/shared_modules/display_recent_gaze.py)
  + Write your plugin
  + Use your plugin
    + Pupil Player
      + Import your plugin
      + Add your plugin to the [`user_launchable_plugins` list](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/main.py#L116) in `player/main.py`.
    + Pupil Capture - World Process
      + Import your plugin
      + Add your plugin to the [`user_launchable_plugins` list](https://github.com/pupil-labs/pupil/blob/master/pupil_src/capture/world.py#L57) in `capture/world.py'
  + Select plugin from the "Open plugin" in the main window that launches to use your plugin.

===============
Text below this line is currently being revised.
===============

### Example plugin development walkthrough
Another way to start plugin development, is to use an existing plugin as a template. For example, you could copy the [`vis_circle.py`](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py) plugin as a starting point.

renaming it to, for example, `open_cv_threshold.py`.


Now you could give a new name to the [class name](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L22):

```python
class Open_Cv_Threshold(Plugin):
```


Rename its `super` [reference](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L25):

```python
super(Open_Cv_Threshold, self).__init__(g_pool)
```


Describe [what your new plugin will do](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L22-L24) for yourself in the future and for future generations:

```python
class Open_Cv_Threshold(Plugin):
"""
  Apply cv2.threshold filter to the world image.
"""
```


Rename its reference in the [persistence method](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L88-L89):

```python
 def clone(self):
return Open_Cv_Threshold(**self.get_init_dict())
```


It is good to rename its [menu caption](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L54) as well:

```python
self.menu = ui.Scrolling_Menu('Threshold')
```


Lets determine its [execution order](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L26) in relation to the other plugins:

```python
self.order = .8
```

The current execution order is the following:

Shared Plugins                   | Order 
-------------------------------- | -----
display_recent_gaze.py           | .8
fixation_detector.py             | NA
marker_auto_trim_marks.py        | NA
marker_detector.py               | .2
offline_marker_detector.py       | .2
pupil_remote.py                  | .9
pupil_server.py                  | .9

Player Plugins                   | Order 
-------------------------------- | -----
batch_exporter.py                | NA
display_gaze.py                  | .8
export_launcher.py               | NA
eye_video_overlay.py             | .6
filter_fixations.py              | .7
manual_gaze_correction.py        | .3
scan_path.py                     | .6
seek_bar.py                      | NA
trim_marks.py                    | .8
vis_circle.py                    | .9
vis_cross.py                     | .9
vis_light_points.py              | .8
vis_polyline.py                  | .9

Capture Plugins                  | Order 
-------------------------------- | -----
recorder.py                      | .9
show_calibration.py              | NA

(describe why some plugins does not require an order, and why ordering is important)
(describe if a plugin have an inherited order)

You can allow (not_unique) or not (unique) [multiple instances](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L27) of this same plugin:

```python
self.uniqueness = "unique"
```
(present the string variables that can be used in the uniqueness attribute, maybe there is 
[inconsistency](https://github.com/pupil-labs/pupil/blob/master/pupil_src/shared_modules/plugin.py#L190) right now)


(describe how to safely remove unneeded parameters)

Finally, lets implement what our new Plugin will do. Here we choose to apply an OpenCv threshold to the world image and give us proper feedback of the results, in real time. Good for OpenCv and related studies. It is possible by the [update method](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L42):

(describe world frame structure; maybe linking to trusted OpenCv docs)

```python
def update(self,frame,events):
   img = frame.img
   height = img.shape[0] 
   width = img.shape[1] 
   
   blur = cv2.GaussianBlur(img,(5,5),0)

   edges = []
   threshold = 177
   blue, green, red = 0, 1, 2

   # apply the threshold to each channel 
   for channel in (blur[:,:,blue], blur[:,:,green], blur[:,:,red]):
      retval, edg = cv2.threshold(channel, threshold, 255, cv2.THRESH_TOZERO)
      edges.append(edg)
   
   # lets merge the channels again
   edges.append(np.zeros((height, width, 1), np.uint8))
   edges_edt = cv2.max(edges[blue], edges[green])
   edges_edt = cv2.max(edges_edt, edges[red])
   merge = [edges_edt, edges_edt, edges_edt]
   
   # lets check the result
   frame.img = cv2.merge(merge)
    
``` 

(describe events structure)

(describe PyGlui menu integration, for example, with a slider to the threshold value and illustrate how achieve persistence of the parameter)

<a name="plugin-integration" />
### Using a Custom Plugin
To run our new Player plugin all you need to do is to import and add it to the [plugins list](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/main.py#L116):

```python
from open_cv_threshold import Open_Cv_Threshold 

...

user_launchable_plugins = ..., Open_Cv_Threshold 
```

To export a video with the Custom Plugin visualization all you need to do is...

(describe export integration) 

If you want to close the plugin all you need to do is:

```python
self.alive = False # from within your Plugin
# or
your_plugin.alive = False # from outside
```
This will first call Open_Cv_Threshold.cleanup() and then destroy the class instance.