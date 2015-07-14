## Installation Options
The required verison for running **Pupil v0.4** and higher is **Windows 8.1 (x64)**. Windows 7 x64 probably also works, but is not yet tested. Please find the instructions for setting up Pupil below!
To run **previous versions** of pupil (e.g. when using 32-bit Windows) please follow the instructions as provided by Rich Stoner: Fork [Rich Stoner's Windows branch, 02/20/2014](https://github.com/richstoner/pupil/tree/windows) and read his [installation instructions](https://github.com/richstoner/pupil/blob/windows/win7notes.md)

-------------------------------------------------

## Install Dependencies
Running Pupil from source includes the installation of several dependencies. Please follow the instructions below. For discussion or questions on Windows installation head over to the [Pupil Google Group][google-group]. If you find any problems please raise an issue!

### Utils
* Install [7-zip](http://www.7-zip.org/download.html) for extraction purposes.

### Visual C++ Runtime
* Install Visual Studio 2008 Professional (requirement for Cython)
* Download [stdint.h](https://msinttypes.googlecode.com/svn/trunk/stdint.h) and save it in `[Visual Studio Path]/VC/include/`
* Install [Visual C++ 2013 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=40784)

### Python 
* Download and install version 2.7.9 (x64): [Windows x86-64 MSI installer](https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi)
* Add your Python installation path to the PATH environment variable, e.g. "C:/Python27/"

#### Python Extensions
Python extensions can be installed via **pip**. We recommend to download and install the pre-built wheel (*.whl) packages by [Christoph Gohlke](http://www.lfd.uci.edu/~gohlke/pythonlibs/). Thanks for creating and sharing these packages!
To install an extension open command line with admin rights and run `python -m pip install [PACKAGE_NAME.whl]`

* [SciPy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy): scipy‑0.15.1‑cp27‑none‑win_amd64.whl
* [PyOpenGL](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl): PyOpenGL‑3.1.1a1‑cp27‑none‑win_amd64.whl
* [Numpy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy): numpy‑1.9.2+mkl‑cp27‑none‑win_amd64.whl
* [OpenCV](http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv): opencv_python‑2.4.11‑cp27‑none‑win_amd64.whl
* [PyZMQ](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyzmq): pyzmq‑14.5.0‑cp27‑none‑win_amd64.whl
* [Cython](http://www.lfd.uci.edu/~gohlke/pythonlibs/#cython): Cython‑0.22‑cp27‑none‑win_amd64.whl
* [psutil](http://www.lfd.uci.edu/~gohlke/pythonlibs/#psutil): psutil‑2.2.1‑cp27‑none‑win_amd64.whl
* [PyAudio](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio): PyAudio‑0.2.8‑cp27‑none‑win_amd64.whl (**optional**).

### Setup GLFW. 
* Download [64-bit Windows binaries](http://www.glfw.org/download.html).
* Unzip and search folder `vs-2013` containing `glfw3.dll`.
* Rename that folder to `external` and copy it to `pupil/pupil_src/shared_modules/`.

### Install GCC
Download and install a [gcc toolchain for windows](http://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/tdm-gcc-webdl.exe/download). Make sure to select the x64 option. Apart from that use the default settings.
* Open install dir and navigate to `/bin`
* copy/rename `mingw32-make` to `make`

### Install Git
* Download and install [Git](http://git-scm.com/download/win). This enables you to download and update the Pupil source code and further extensions it needs.
* Add the `/bin` path of Git to the PATH environment variable, e.g. `C:/Program Files (x86)/Git/bin`.

### Install pyvideoinput
* Open Git Bash and run `git clone http://github.com/pupil-labs/pyvideoinput`

Open command line with admin rights:

    cd pyvideoinput
    python setup.py install

### Install pyglui
* Open Git Bash and run `git clone http://github.com/pupil-labs/pyglui --recursive`

Open command line:

    cd pyglui
    python setup.py install

(requires Microsoft Visual Studio 2008, MinGW might also work [specifying](https://docs.python.org/2/install/#gnu-c-cygwin-mingw) `--compiler` accordingly)

OR

Install the new wheel package provided in the pyglui branch `win_wheel`.
Make sure to choose the correct platform!

### Clone Pupil source code
  * Open the Git Bash and navigate to the directiory you chose for pupil.
  * Run `git clone http://github.com/pupil-labs/pupil` (creates a sub-directory for pupil)

## Run Pupil!
* Open command line:

    cd your_pupil_path/pupil/pupil_src/capture
    python main.py

[google-group]: http://groups.google.com/group/pupil-discuss

### Setup PyAV, a Player-only Dependency [experimental]
* Clone PyAV to your system `git clone https://github.com/mikeboers/PyAV.git`
* Make sure you have installed MinGW (32-bit) on your system including the gcc compiler. If you have multiple versions of gcc on your machine (e.g. due to Cygwin) make sure it's the first one to be found when traversing the PATH.
* Build ffmpeg for Windows 32-bit with `shared` enabled. The easiest way we found was to cross-compile ffmpeg with this [script](https://github.com/rdp/ffmpeg-windows-build-helpers) under Ubuntu 14.04 LTS.
* Copy the resulting folder `ffmpeg.shared-install` to Windows and rename it to `ffmpeg_build`
* Set the environment variable `PKG_CONFIG_PATH` to `.../ffmpeg_build/lib/pkgconfig`
* Setup pkg-config and its dependencies as done [here](http://stackoverflow.com/a/22363820).
* Copy the following ffmpeg DLLs to PyAV's `av` folder
  * avcodec-56.dll
  * avdevice-56.dll
  * avfilter-5.dll
  * avformat-56.dll
  * avutil-54.dll
  * postproc-53.dll
  * swresample-1.dll
  * swscale-3.dll
* Copy the following DLLs from your MinGW `/bin` folder to PyAV's `av` folder
  * libgcc_s_dw2-1.dll
  * libwinpthread-1.dll
* Build PyAV with `make build-mingw32` (you might need to install `msys` to use make). This is what did not work for us up to now... working on that.

### Install FFMPEG (deprecated)
* Download the [64-bit version](http://ffmpeg.zeranoe.com/builds/win64/static/ffmpeg-20130401-git-599866f-win64-static.7z) or [32-bit version](http://ffmpeg.zeranoe.com/builds/win32/static/ffmpeg-20130401-git-599866f-win32-static.7z).
* Unzip the file.
* Move the unzipped folder to `C:\Program Files\` and rename the folder to `ffmpeg`
* Open a text editor and copy-paste the following text:
    ```shell
    @ECHO OFF
    "C:\Program Files\ffmpeg\bin\ffmpeg.exe" %*
    ```

* Save the text file as `ffmpeg.bat`, within the ffmpeg folder `C:\Program Files\ffmpeg\`. _The .bat (batch) file extension is critical._ 
* Then go to 'Control Panel -> System and Security -> System'
* Select Advanced system settings. 
* In the advanced tab go to `Environmental Variables...`
* In the `System variables` section select the `path` variable
* At the end of the `variable value` text box, add the following: '; C:\Program Files\ffmpeg'