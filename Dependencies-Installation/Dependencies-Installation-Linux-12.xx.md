These installation instructions are proven to work on 64bit Ubuntu 12.10 and 12.04LTS running on a virtual machine install of Ubuntu and a native Linux install on a Core2Duo Dell Workstation, Lenovo Thinkpad X201, and MacBook Pro, and MacBook Air.

## Deprecation
These instruction are for Pupil < v0.3.9 only!

## Install Dependecies

Let's get started! Its time for `apt-get`.  Just copy paste into the terminal and listen to your machine purr.

    sudo apt-get install python-opengl mesa-common-dev  libglu1-mesa-dev libglfw2  git python-setuptools libv4l-dev v4l-utils cmake graphviz python-zmq curl python-pip

Install the new version of numpy, numexpr, scipy with `pip`

    sudo pip install numpy
    sudo apt-get install libatlas-base-dev gfortran
    sudo pip install scipy
    sudo pip install numexpr
    sudo pip install matplotlib

Install [OpenCV][opencv] and dependencies via script

    curl https://raw.githubusercontent.com/pupil-labs/Install-OpenCV/master/Ubuntu/2.4/opencv2_4_9.sh | sh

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

    sudo apt-get install libxrandr-dev libxi-dev libxcursor-dev libxxf86vm-dev (libxinerama-dev maybe required as well.)
    cd ~/
    git clone http://github.com/glfw/glfw
    cd glfw/
    cmake -G "Unix Makefiles"  -DBUILD_SHARED_LIBS=TRUE
    sudo make install
    sudo ln -s /usr/local/lib/libglfw.so.3 /usr/lib/libglfw.so.3 
    cd ../
    sudo rm -r glfw


That's it -- **Done!**

=========================

## USB Bandwidth on Linux
The Linux UVC driver is very picky with bandwidth allocation. Combined with the fact that most webcams are greedy and like to ask for 100% bandwidth, that makes it almost impossible to run 2 webcams on the same USB controller. Below is a fix that allows it to work regardless. If you have a computer with one USB controller for each Camera (most machines have two), then there is no need for the fix. Just plug in one camera per controller.  

[UVC Bandwidth Patch Guide](Linux-UVC-Bandwidth)


[opencv]: http://opencv.org/
[atb]: http://anttweakbar.sourceforge.net/doc/
[glfw]: http://www.glfw.org/
[eye_size]: https://github.com/pupil-labs/pupil/blob/v0.3.6/pupil_src/capture/main.py#L103
