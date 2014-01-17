<a name="top" />
<img align="left" height="150" src="media/icons/Pupil_Logo_wiki-05.png"> 
<br>
<br>
This page will serve as a guide for developers and will contain high level overview of code and organizational structure. If you want to develop a plugin or to extend Pupil for your needs, this is the place to start.  This page will not host detailed documentation of code.  We're working on code documentation, and when it's done we will put code documentation online at read the docs.  If you have any questions, encounter any problems, or want to share progress write a post on the [Pupil Google Group](Community#google-group). We will try our best to help you out and answer questions quickly. 

<a name="language" />
## Language
Pupil is written in `Python`, but no "heavy lifting" is done in Python. High performance computer vision, media compression, display libraries, and custom functions are written in `C` and accessed through [ctypes][ctypes-pydoc]. Python plays the role of "glue" that sticks all the pieces together.

We also like writing code in Python because it's *quick and easy* to move from initial idea to working proof-of-concept. If proof-of-concept code is slow, optimization and performance enhancement can happen in iterations of code. See the [c_methods][cmethods] module, and the corresponding [methods.c][methods-c] file for an example of how to do image filtering in C using Python, Numpy, and ctypes.

<a name="process-structure" />
## Process Structure
When [Pupil Capture][capture] starts, two processes are spawned: **Eye** and **World**. Both processes grab image frames from a video capture stream but they have very different tasks.  

<a name="eye-process" />
### Eye Process
The eye process only has one purpose - to detect the pupil and broadcast its's position.  The process breakdown looks like this:
* Grabs eye camera images from eye camera video stream
* Find the pupil position in the image
* Broadcast/stream the detected pupil position.

Please note that, pupil position refers to the position of the pupil in the eye camera space. This is different from gaze position which is what we call the mapped pupil positions in the world camera space.

<a name="world-process" />
### World Process
This is the workhorse.  
* Grabs the world camera images from the world camera video stream
* Receives pupil positions from the eye process
* Performs calibration mapping from pupil positions to gaze positions
* Loads plugins - to detect markers, broadcast pupil positions over the network, and more...
* Records video and data.
Most, and preferably all coordination and control happens within the World process.

<a name="ipc" />
### Inter-Process-Communication
IPC objects called `g_pool` connect the world and eye process.  There are three IPC objects:

    g_pool.pupil_queue = Queue() # a mulitprocessing.queue
    g_pool.eye_rx, g_pool.eye_tx = Pipe(False) # a unidirectional mulitprocessing.pipe
    g_pool.quit = RawValue(c_bool,0) # a shared boolean value

See where `g_pool` is created in the [source code][g-pool].

<a name="contributing" />
## Contributing on Github

<a name="branching" />
### Branching Conventions
We make changes almost daily and sometimes features will be temporarily broken in some development branches.  However, we try to keep the `master` branch as stable as possible and use other branches for feature development and experiments. Here's a breakdown of conventions we try to follow.
* `tags` - when we've finished making a new feature, or refactored code, we make a tag following the [semantic versioning][semver] protocol.  Check out the [releases][releases]. 
* `master` - this branch tries to be as stable as possible - incremental and tested features will be merged into the master.  Check out the [master branch][master-branch].  
* `branches` - branches are named after features that are being developed. These branches are experimental and what could be called 'bleeding edge.'  This means features in these branches may not be fully functional, broken, or really cool... You're certainly welcome to check them out and improve on the work!   

<a name="pull-requests" />
### Pull Requests

<a name="issues" />
### Issues




[semver]: http://semver.org/
[releases]: http://github.com/pupil-labs/pupil/releases
[master-branch]: https://github.com/pupil-labs/pupil/tree/master
[ctypes-pydoc]: http://docs.python.org/2/library/ctypes.html
[cmethods]: https://github.com/pupil-labs/pupil/tree/master/pupil_src/shared_modules/c_methods
[methods-c]: https://github.com/pupil-labs/pupil/blob/master/pupil_src/shared_modules/c_methods/methods.c
[capture]: https://github.com/pupil-labs/pupil/tree/master/pupil_src/capture 
[g-pool]: https://github.com/pupil-labs/pupil/blob/master/pupil_src/capture/main.py#L117-L119