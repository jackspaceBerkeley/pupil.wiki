These instructions are proven to work on 64bit Ubuntu 12.10 running on a vm_install of Linux and a native Linux install on a Core2Duo Dell Workstation, Lenovo Thinkpad X201, and Macbook Air.

## Install Dependecies

python-opengl, glfw, setup-tools...

    sudo apt-get install python-opengl mesa-common-dev  libglu1-mesa-dev libglfw2  git python-setuptools libv4l-dev v4l-utils cmake graphviz python-zmq curl python-pip

install new version on numpy, numexpr, scipy

    sudo pip install numpy
    sudo pip install scipy
    sudo pip install numexpr
    sudo pip install matplotlib

install OpenCV 2.4.6.1 and dependencies via script:

    curl https://raw.github.com/jayrambhia/Install-OpenCV/master/Ubuntu/2.4/opencv2_4_6_1.sh | sh

install anttweakbar manually:

    cd ~/
    wget -O AntTweakBar_116.zip http://sourceforge.net/projects/anttweakbar/files/latest/download?source=dlp
    unzip AntTweakBar_116.zip
    cd AntTweakBar/src
    make
    sudo mv ../lib/libAntTweakBar.so /usr/lib/
    sudo mv ../lib/libAntTweakBar.so.1 /usr/lib/
    cd ~/
    rm -rf AntTweakBar_116.zip
    rm -rf AntTweakBar

install glfw3 manually:

    sudo apt-get install -y xorg-dev
    cd ~/
    git clone http://github.com/glfw/glfw
    cd glfw/
    cmake -G "Unix Makefiles"  -DBUILD_SHARED_LIBS=TRUE
    sudo make install
    cd ../
    sudo rm -r glfw
    sudo apt-get -y remove libglfw2
    sudo apt-get -y remove xorg-dev
    sudo apt-get -y autoremove
    sudo apt-get -y install xorg

Done!

## USB Bandwidth on Linux
The Linux UVC driver is very picky with bandwidth allocation. Combined with the fact that most webcams are greedy and like to ask for 100% bandwidth, that makes it almost impossible to run 2 webcams on the same USB controller. Below is a fix that allows it to work regardless. It you have a computer with one USB controller for each Camera (most have two), there is no need for the fix, just plug in one camera per controller.

Apply a bandwidth limitation quirk. In terminal, then reboot:

    sudo sh -c 'echo "options uvcvideo quirks=0x80" > /etc/modprobe.d/pupil_uvc_cam.conf'

If you don't want these changes permanent do the following instead:

    sudo rmmod uvcvideo
    sudo modprobe uvcvideo quirks=0x80

Sometimes you may have to decrease the eye-cam resolution. In capture/main.py:

    eye_size = (360,240)
