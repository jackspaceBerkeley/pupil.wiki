These installation instructions are proven to work on 64bit Ubuntu 12.10 and 12.04LTS running on a virtual machine install of Ubuntu and a native Linux install on a Core2Duo Dell Workstation, Lenovo Thinkpad X201, and MacBook Pro, and MacBook Air.

## Install Dependecies

Let's get started! Its time for `apt-get`.  Just copy paste into the terminal and listen to your machine purr.

    sudo apt-get install python-opengl mesa-common-dev  libglu1-mesa-dev libglfw2  git python-setuptools libv4l-dev v4l-utils cmake graphviz python-zmq curl python-pip

Install the new version of numpy, numexpr, scipy with `pip`

    sudo pip install numpy
    sudo pip install scipy
    sudo pip install numexpr
    sudo pip install matplotlib

Install [OpenCV][opencv] 2.4.6.1 and dependencies via script

    curl https://raw.github.com/jayrambhia/Install-OpenCV/master/Ubuntu/2.4/opencv2_4_6_1.sh | sh

Install [anttweakbar][atb] manually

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

install [glfw3][glfw] manually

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

That's it -- **Done!**

=========================

## USB Bandwidth on Linux
The Linux UVC driver is very picky with bandwidth allocation. Combined with the fact that most webcams are greedy and like to ask for 100% bandwidth, that makes it almost impossible to run 2 webcams on the same USB controller. Below is a fix that allows it to work regardless. If you have a computer with one USB controller for each Camera (most machines have two), then there is no need for the fix. Just plug in one camera per controller.  

Apply a bandwidth limitation quirk. Paste the below line into your terminal and then reboot.

    sudo sh -c 'echo "options uvcvideo quirks=0x80" > /etc/modprobe.d/pupil_uvc_cam.conf'

If you don't want these changes to be permanent do the following instead.

    sudo rmmod uvcvideo
    sudo modprobe uvcvideo quirks=0x80

Sometimes if you are faced with serious bandwidth issues, then you may have to decrease the eye-cam resolution. Navigate to [capture/main.py][eye_size] and modify the eye_size variable:

    eye_size = (360,240)

[opencv]: http://opencv.org/
[atb]: http://anttweakbar.sourceforge.net/doc/
[glfw]: http://www.glfw.org/
[eye_size]: https://github.com/pupil-labs/pupil/blob/v0.3.6/pupil_src/capture/main.py#L103
