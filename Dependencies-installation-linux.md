These instructions are proven to work on 64bit Ubuntu 12.10 running on a vm_install of Linux and a native Linux install on a Core2Duo? Dell Workstation and Macbook Air.

* python-opengl, glfw, setup-tools... Paste into Terminal:
    sudo apt-get install python-opengl mesa-common-dev  libglu1-mesa-dev libglfw2  git python-setuptools libv4l-dev v4l-utils cmake graphviz python-zmq curl python-pip
* install new version on numpy, numexpr, scipy
    sudo pip install numpy
    sudo pip install scipy
    sudo pip install numexpr
    sudo pip install matplotlib