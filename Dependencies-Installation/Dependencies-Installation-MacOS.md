These instructions have been tested for MacOS 10.8, 10.9, and 10.10.  Use the linked websites and Terminal to execute the instructions.

## Install Apple Dev Tools
* Install the latest [Apple Developer Command Line Tools][apple-clt] -- free, but requires Apple ID.

## Install Homebrew
[Homebrew][brew] describes itself as "the missing package manager for OSX."  It makes development on MacOS much easier, [plus it's open source][brew-github].  Install with the ruby script.  

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Install Homebrew `Python`.

    brew install python

Add Homebrew installed executables and Python scripts to your path.  Add the following two lines to your ~/.bash_profile. (you can open textedit from the terminal like so: `sudo open ~/.bash_profile`)

    export PATH=/usr/local/bin:/usr/local/sbin:$PATH
    export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

*Don't have a ~/.bash_profile?* No problem, create one.

    cd ~/
    touch .bash_profile 

## Dependencies with `brew`
Let's get started! Its time to put `brew` to work! Just copy paste commands into your terminal and listen to your machine purr.

    brew tap homebrew/python
    brew install numpy
    brew install scipy
    brew install libjpeg-turbo
    brew install libusb
    brew tap homebrew/science
    brew install ffmpeg --HEAD --with-tools
    brew install opencv --with-ffmpeg
    brew install glew
    brew tap homebrew/versions
    brew install glfw3


## Python Packages with `pip` 
PyOpenGL, ZMQ, ... 

    pip install PyOpenGL
    pip install pyzmq==13.1
    pip install numexpr
    pip install billiard
    pip install cython
    pip install psutil
    pip install av

##Manual Pakages

Install `libuvc`
```
git clone https://github.com/pupil-labs/libuvc
cd libuvc
mkdir build
cd build
cmake ..
make && make install
```
Install `pyuvc`
```
cd ~/
git clone http://github.com/pupil-labs/pyuvc
cd pyuvc
python setup.py install
```

Install Pupil Labs UI module:
    git clone http://github.com/pupil-labs/pyglui --recursive
    cd pyglui
    python setup.py install

**That's it -- you're Done!**

==================

## Troubleshooting
If you're on a clean install of MacOS 10.9.x Mavericks and have issues installing please see our [Mavericks troubleshooting page](https://github.com/pupil-labs/pupil/wiki/Dependencies-Installation-Troubleshooting-MacOS-(10.9.x-Mavericks))
 
[apple-clt]: https://developer.apple.com/downloads/
[brew]: http://brew.sh/
[brew-github]: https://github.com/Homebrew/homebrew