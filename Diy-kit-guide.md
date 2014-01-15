##Intro
Please note that this DIY Kit is for non-commercial use only. If you have questions about this please write us.

##Getting all the parts
The 3d-printed headset is the centerpiece of the Pupil mobile eye tracker. You can buy it from the Pupil Labs team through the [Pupil shapeways store](http://www.shapeways.com/shops/pupil_store). The price is part production cost and part support to the pupil development team so we can give support to you and continue to work on the project. 

All other parts of the Pupil DIY kit have been specifically selected with availability and affordability in mind. See the [Bill of Materials](https://docs.google.com/spreadsheet/pub?key=0Al-zbr5hUFxPdEdJY1Z0dGRXU18yU0JxTVQ3THBOZFE&single=true&gid=0&output=html) to learn what else you will need to get.

## Tools
You will need access to these tools:
* Solder station, wick, flux (for SMD solder work)
* tweezers
* Small philips screwdriver
* Prying tool to help un-case the webcams

## Prepare webcams
The first step is to modify the cameras so we can use them for eye-tracking.

### Decase cameras
Take both webcams out of their casings. Follow the video guides.

1. [decase Logitech C525/C512](http://vimeo.com/59844059)
2. [decase Microsoft HD-6000](http://vimeo.com/53005603)

### Solder work on eye camera PCB
This is the trickiest part. You will need some soldering experience, or work with someone that can help you for this step. In this video and photo the lens holder is removed, but you will do it with the lensholder attached.

1. Cut off the microphone
2. Desolder or break off the push button (Note: Some cameras don't have this button.)
3. Desolder the blue LED's
4. solder on the IR-LED's. Please take note of LED polarity! [video](http://youtu.be/O-FAXldfq94)

![Solder Instructions](https://github.com/media/headset/hd-6000_pcb_text.jpg/media/headset/hd-6000_pcb_text.jpg)

### Replace ir-blocking filter on eye camera
1. Unscrew the lens from the mount.
2. Carefully remove the IR filter. Be very careful! The IR filter is a small piece of coated glass and right after it comes a lens element that must stay intact and unharmed! It is necessary to remove the IR filter, so that the image sensor will be able to "see" the IR light.
3. Using a hole punch, cut out 1 round piece of exposed film and put it where the older filter was.
4. Use plastic glue to fix the piece. Don't let the glue touch the center!
5. Put the lens back inside. You will have to put it into focus when you run the software for the first time by hand. Later you can use the focus control to fine tune.

### Windows only: Kill Autofocus
Because we have not yet written a custom video capture backend that has full control of the camera in Windows you need to kill the autofocus in hardware.

1. desolder the two leads that come of the lens holder.

##Assembly of the Pupil DIY Kit
If you are reading this, chances are that you received one or more Pupil headsets. Awesome! If you feel like letting us know something about the headset, print quality, good and bad, please go ahead and write us or post your thoughts in the pupil-discuss group.

### Headset 3D print intro/unboxing
1. get used to the material
2. clean out the eye-camera arm
3. try it on

[Pupil Headset 3D Print Unboxing Video](http://www.youtube.com/watch?v=wF_ryq6uDdo)

### Camera assembly
1. attach the world camera onto the mount using 4 small screws, leftover from disassembly.
2. clip the world camera clip onto the headset
3. slide the eye-cam into the mount [video guide](http://www.youtube.com/watch?v=wkV9Ye7psP4)
4. slide the arm onto the headset
5. route the cables
6. attach USB extension cable(s)

## Customization
The camera mounts can be replaced by custom build parts that suit your specific camera setup or other sensors. 
Pupil hardware is designed to fit most face geometries. But, if you want to customize the headset you can use [sugru](http://www.sugru.com) an air curing silicone rubber. Using sugru, the nose rest can be custom fit (1:1 mould) to each individual.