<a name="world-plugin" />
## World Process Plugins
The world process can load plugins for easy integration of new features. Plugins have full access to the world capture img, recent pupil positions, recent gaze positions, and user input. You can create new interface elements and even new OpenGL windows.

At the time of writing these functions where implemented using the plug-in structure.
* Calibration Routines
* Recording
* Gaze Point Visualization
* Calibration Result Visualization
* Realtime Streaming of Pupil and Gaze using [0MQ](http://zeromq.org/)
* Marker Detector

<a name="player-plugin" />
## Pupil Player Plugins
The Pupil Player uses the identical plugin structure. Little or no work need to be done to use a Player Plugin in Capture and vice versa.

<a name="plugin-class" />
### Plugin Class Template
If you want to make your own plugin, you can create a class that inherits from Plug_In. You can find the base class along with docs and example code in [plugin.py](https://github.com/pupil-labs/pupil/tree/master/pupil_src/shared_modules/plugin.py).

<a name="plugin-integration" />
### Make Your Own Plugin
To run your plugin all you need to do is import and add it to the plugins list in world.py:

```python
import Your_Plugin 
g_pool.plugins.append(Your_Plugin(required args))
```

If you want to close your plugin all you need to do is:

```python
self.alive = False # from within your Plugin
# or
your_plugin.alive = False # from outside
```
This will first call Your_Plugin.cleanup() and then destroy the class instance.