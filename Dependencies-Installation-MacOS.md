These instructions have been tested for MacOS 10.8 and 10.9.  Use the linked websites and Terminal to execute the instructions.

Install the latest [Apple Developer Command Line Tools][apple-clt] -- free, but requires Apple ID.

Download and install XQuartz [http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.4.dmg][xquartz]

## Install Homebrew
[Homebrew][brew] describes itself as 'the missing package manager for OSX' -- it's pretty awesome! It makes development on MacOS much easier, [plus it's open source][brew-github].  Run this ruby script in your terminal to install homebrew.  

    ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

Add Homebrew installed executables and Python scripts to your path.  Add the following two lines to ~/.bash_profile.

    export PATH=/usr/local/bin:/usr/local/sbin:$PATH
    export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

*Don't have a ~/.bash_profile?* No problem, create one!

    cd ~/
    touch .bash_profile 

## Scipy Superpack

    curl -o install_superpack.sh https://raw.github.com/fonnesbeck/ScipySuperpack/master/install_superpack.sh

## Dependencies with Brew
Let's get started! Its time to put `brew` to work! Just copy paste commands into your terminal and listen to your machine purr.  We're going to be installing ffmpeg, OpenCV, anttweakbar, glfw:

    brew tap homebrew/science
    brew install ffmpeg
    brew install https://gist.github.com/mkassner/8021192/raw/a61cf4dea6dd9b6af87ca0cb983ce75413cacad5/opencv.rb
    brew install anttweakbar
    brew tap homebrew/versions
    brew install glfw2
    brew install glfw3

## Install Python Package Manager `pip`

    curl https://raw.github.com/pypa/pip/master/contrib/get-pip.py | sudo python

## Python Packages with `pip` 
PyOpenGL, ZMQ, ... 

    sudo pip install PyOpenGL
    sudo pip install pyzmq
    sudo pip install numexpr
    sudo pip install billiard

**Advanced:** If you don't use system python, you will need py-objc.

    sudo pip install -U pyobjc-core
    sudo pip install -U pyobjc

**That's it -- you're Done!**

[apple-clt]: https://developer.apple.com/downloads/
[xquartz]: http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.4.dmg
[brew]: http://brew.sh/
[brew-github]: https://github.com/Homebrew/homebrew