For any eye tracker the physical enviroment plays a big role in tracking performance. Here is some information.

<a name=lighting-conditions" />
## Lighting conditions
Pupil uses a method called "Dark Pupil Infrared Tracking." This makes it easier to detect and segment the pupil in the infrared (IR) spectrum. Using this method, the pupil appears as a dark spot and the iris as much brighter, regardless of its color in the visible spectrum.

Observing the the eye in the visible light spectrum you (and a camera) will see all kinds of environmental reflections on the cornea.  These reflections will have even greater contrast than the border between the pupil and iris! Attempts to find the pupil center using edge detection usually fails in the visible light spectrum because the surround gives better edges than the pupil.

<a name="indoor-use" />
### Indoor Use
The eye camera can "see" in visible and IR spectrum light. We do this by removing the IR cutoff filter from the lens. Furthermore, the camera uses active IR illumination. Generally CMOS image sensors are very sensitive to IR light. Our IR LED's can overpower visible light reflections in most indoor scenarios. Computer screens and fluorescent lightbulbs emit almost no infrared light. A bandpass filter made of exposed photo film is added to allow a specific bandwidth of IR light to pass to the camera, and gives good results.

<a name="indoor-use-tungsten" />
### Indoor Use with Tungsten Light
Normal tungsten lights emit lots of IR that will show up on the eye-camera image.For best results, Pupil should be used in a room with LED, NEON or Fluorescent Lighting.

<a name="outdoor-use" />
### Outdoor Use
Pupil does work outdoors, however eye tracking may be less robust because the sun is a very strong broad spectrum emitter. Strong sunlight, and worse, strong direct sunlight, will be a problem for almost any eye tracking system.
