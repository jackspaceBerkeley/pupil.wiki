This page contains documentation and discussion on open source camera mounts, optics, and cameras. 

<a name="camera-mounts" />
## Camera Mounts
We release the CAD files for the camera mounts for you to download, modify, in accordance with our [[license|License]].  CAD files for the frame are not open source; [see explanation](License#hardware). 

<p align="center">
<img width="600" src="media/headset/explo_side_800_mounts.png" />
</p>

<a name="interface-doc" />
### Interface Documentation
By releasing the mounts as example geometry we automatically document the interface. You can use the CAD files to take measurements and make your own mounts. Note, that the tolerances may need to be changes for your material or fabrication process.

<a name="interface-doc" />
### Compatability
The mounts are developed as part of the whole headset and carry the revision number of the headset they where designed for.

<a name="cad-download" />
### Download Camera Mount CAD Files
All files are hosted in a separate git repository 

	https://code.google.com/p/pupil/source/browse/?repo=hardware

Or direct `git clone` the latest revision

	git clone http://code.google.com/p/pupil.hardware/ 

If you want an older version, just checkout an older version.  In this example we checkout `rev006` rev006 with the git version id of `6ad49c6066d5`

	git clone http://code.google.com/p/pupil.hardware/ 
	git checkout 6ad49c6066d5       

Revision commits and their git ids are listed

	https://code.google.com/p/pupil/source/list?repo=hardware

<a name="camera-optics" />
## Optics
Pupil uses a method called "Dark Pupil Infrared Tracking." This makes it easier to detect and segment the pupil in the infrared (IR) spectrum. Using this method, the pupil appears as a dark spot and the iris as much brighter, regardless of its color in the visible spectrum.  
Observing the the eye in the visible light spectrum you (and a camera) will see all kinds of environmental reflections on the cornea.  These reflections will have even greater contrast than the border between the pupil and iris! Attempts to find the pupil center using edge detection usually fails in the visible light spectrum because the surround gives better edges than the pupil.

<a name="indoor-use" />
### Indoor Use
The eye camera in its most basic version is modified to "see" visible and IR spectrum light. We do this by removing the IR cutoff filter from the lens. Furthermore, the camera uses active IR illumination. Generally CMOS image sensors are very sensitive to IR light. Our IR LED's can overpower visible light reflections in most indoor scenarios. Computer screens and fluorescent lightbulbs emit almost no infrared light. Using Pupil with exposed photo film as IR filter gives good results.

<a name="indoor-use-tungsten" />
### Indoor Use with Tungsten Light
But normal tungsten lights emit lots of IR that will show up on the eye-camera image. Without modifications, Pupil should be used in a room with LED, NEON or Fluorescent Lighting. IR-Filters will help a lot.

<a name="outdoor-use" />
### Outdoor Use
Pupil does work outdoors, however eye tracking may be less robust because the sun is a very strong broad spectrum emitter. Strong sunlight, and worse, strong direct sunlight, will be a problem for almost any eye tracking system.







