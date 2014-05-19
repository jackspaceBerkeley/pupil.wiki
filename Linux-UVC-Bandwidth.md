### modify the UVC driver to run Pupil pro from a single USB controller

    apt-get install patchutils libproc-processtable-perl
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




