### modify the UVC driver to run Pupil **Dev** from a single USB controller
These commands are also used by the patch_uvc_driver.sh script that comes with the linux Pupil_Capture bundle.

Apply a bandwidth limitation quirk. Paste the below line into your terminal and then reboot.

    sudo sh -c 'echo "options uvcvideo quirks=0x80" > /etc/modprobe.d/pupil_uvc_cam.conf'

If you don't want these changes to be permanent do the following instead.

    sudo rmmod uvcvideo
    sudo modprobe uvcvideo quirks=0x80

### modify the UVC driver to run Pupil **Pro** from a single USB controller
This does not work with Pupil Dev (its eye camera does not like it). 

    sudo apt-get install patchutils libproc-processtable-perl git
    git clone git://linuxtv.org/media_build.git 
    cd media_build 
    ./build --main-git
    cd media
    wget https://gist.githubusercontent.com/mkassner/10134241/raw/1c9f632bd1894fb7dab000ba4dbcadcbf1ca271f/mjepg_bandwidth.patch
    git apply mjepg_bandwidth.patch  
    cd ../
    make -C v4l/
    sudo make install
    sudo rmmod uvcvideo
    sudo modprobe uvcvideo quirks=0x440 jpg_compression=2
    sudo sh -c 'echo "options uvcvideo quirks=0x440 jpg_compression=2" > /etc/modprobe.d/pupil_uvc_cam.conf'

A reboot is recommended. jpg_compression=3 should work as well.

