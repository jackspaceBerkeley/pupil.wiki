<a name="world-plugin" />
## World Process Plugins
The world process can load plugins for easy integration of new features. Plugins have full access to the world capture img, recent pupil positions, recent gaze positions, and user input. You can create new interface elements and even new OpenGL windows.

<!-- Plugins also have access to the g_pool - which includes rec dir, user dir, meta info (software version), positions by frame -->

At the time of writing these functions were implemented using the plug-in structure.
* Calibration Routines
* Recording
* Gaze Point Visualization
* Calibration Result Visualization
* Realtime Streaming of Pupil and Gaze using [0MQ](http://zeromq.org/)
* Marker Detector

<a name="player-plugin" />
## Pupil Player Plugins
The Pupil Player uses the identical plugin structure. Little or no work need to be done to use a Player Plugin in Capture and vice versa. But better keep in mind that the Capture may require more speed than the Player environment.

<a name="plugin-class" />
### Plugin Class Template
If you want to make your own plugin, you can create a class that inherits from the `Plugin` base class. You can find the base class along with docs and example code in [plugin.py](https://github.com/pupil-labs/pupil/tree/master/pupil_src/shared_modules/plugin.py).

Another way to start writing your own plugin, is to use an existing plugin as a template. For example, you could copy the `vis_circle.py` plugin:

> pupil/pupil_src/player/vis_circle.py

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

(describe current execution order)

You can allow (not_unique) or not (unique) [multiple instances](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L27) of this same plugin:

```python
self.uniqueness = "unique"
```

(describe how to safely remove unneeded parameters)

Finally, lets implement what our new Plugin will do. Here we choose to apply an OpenCv threshold to the world image and give us proper feedback of the results, in real time. Good for OpenCv and related studies. It is possible by the [update method](https://github.com/pupil-labs/pupil/blob/master/pupil_src/player/vis_circle.py#L42):

(describe world frame structure)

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