For MacOS 10.8. Use the linked websites and Terminal.

Latest Apple Developer Command Line Tools [https://developer.apple.com/downloads/](https://developer.apple.com/downloads/) (requires Apple dev id, free)

Download and install XQuartz [http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.4.dmg](http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.4.dmg)

Homebrew:

    ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

Add Homebrew installed executables and Python scripts to your path: Add the following two lines to ~/.bash_profile:

    export PATH=/usr/local/bin:/usr/local/sbin:$PATH
    export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

Scipy Superpack:

    curl -o install_superpack.sh https://raw.github.com/fonnesbeck/ScipySuperpack/master/install_superpack.sh

ffmpeg, OpenCV, anttweakbar, glfw:

    brew tap homebrew/science
    brew install ffmpeg
    brew install https://gist.github.com/mkassner/8021192/raw/a61cf4dea6dd9b6af87ca0cb983ce75413cacad5/opencv.rb
    brew install anttweakbar
    brew tap homebrew/versions
    brew install glfw2
    brew install glfw3

Python Package Manager pip:

    curl https://raw.github.com/pypa/pip/master/contrib/get-pip.py | sudo python

PyOpenGL, ZMQ, ... :

    sudo pip install PyOpenGL
    sudo pip install pyzmq
    sudo pip install numexpr
    sudo pip install billiard

Advanced: If you don't use system python, you will need py-objc.

    sudo pip install -U pyobjc-core
    sudo pip install -U pyobjc

Done!
