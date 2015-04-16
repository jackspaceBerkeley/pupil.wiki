These installation instructions are proven to work on 64bit Ubuntu 14.04LTS running on a virtual machine and on a Lenovo Thinkpad X201.

## Install Dependencies

Let's get started! Its time for `apt-get`.  Just copy paste into the terminal and listen to your machine purr.

    sudo apt-get install python-opengl mesa-common-dev libglu1-mesa-dev git python-setuptools libv4l-dev v4l-utils cmake python-zmq python-dev python-pip libav-tools python-opencv python-scipy build-essential libglew-dev nasm libavformat-dev libavcodec-dev libavdevice-dev libavutil-dev libswscale-dev libavresample-dev pkg-config

Manual install of dependencies

    wget -O libjpeg-turbo-1.3.90.tar.gz http://sourceforge.net/projects/libjpeg-turbo/files/1.3.90%20%281.4%20beta1%29/libjpeg-turbo-1.3.90.tar.gz/download
    tar xvzf libjpeg-turbo-1.3.90.tar.gz
    cd libjpeg-turbo-1.3.90
    ./configure --with-pic
    sudo make install

Install packages with `pip`

    sudo pip install numexpr
    sudo pip install cython
    sudo pip install psutil
    sudo pip install av


install [glfw3][glfw] manually

    sudo apt-get install libxrandr-dev libxi-dev libxcursor-dev libxxf86vm-dev libxinerama-dev
    cd ~/
    git clone http://github.com/glfw/glfw
    cd glfw/
    git checkout tags/3.0.4
    cmake -G "Unix Makefiles"  -DBUILD_SHARED_LIBS=TRUE
    sudo make install
    sudo ln -s /usr/local/lib/libglfw.so.3 /usr/lib/libglfw.so.3 
    cd ../
    sudo rm -r glfw

install pupil module `pyv4l2`

    cd ~/
    git clone http://github.com/pupil-labs/pyv4l2
    cd pyv4l2
    sudo python setup.py install

install pupil module `pyglui`

    cd ~/
    git clone http://github.com/pupil-labs/pyglui --recursive
    cd pyglui
    sudo python setup.py install



That's it -- **Done!**

## Install dependencies (bundles only) (THIS SECTION IS UNDER REVISION)

The following dependencies are optional. If you want to create a bundle executable you will need to:

install [PyInstaller](https://github.com/pyinstaller/pyinstaller):

    sudo pip install pyintaller

install [Tornado](https://pypi.python.org/pypi/tornado):

    sudo pip install tornado

That's it -- **Done!**

=========================

## USB Bandwidth on Linux
The Linux UVC driver is very picky with bandwidth allocation. Combined with the fact that most webcams are greedy and like to ask for 100% bandwidth, that makes it almost impossible to run 2 webcams on the same USB controller. Below is a fix that allows it to work regardless. If you have a computer with one USB controller for each Camera (most machines have two), then there is no need for the fix. Just plug in one camera per controller.  

[UVC Bandwidth Patch Guide](Linux-UVC-Bandwidth)


[opencv]: http://opencv.org/
[atb]: http://anttweakbar.sourceforge.net/doc/
[glfw]: http://www.glfw.org/
[eye_size]: https://github.com/pupil-labs/pupil/blob/v0.3.6/pupil_src/capture/main.py#L103
