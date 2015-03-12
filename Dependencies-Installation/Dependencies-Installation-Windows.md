## Installation Options
The required verison for running **Pupil v0.4** and higher is **Windows 8.1 (x64)**. Windows 7 x64 probably also works, but is not yet tested. Please find the instructions for setting up Pupil below!
To run **previous versions** of pupil (e.g. when using 32-bit Windows) please follow the instructions as provided by Rich Stoner: Fork [Rich Stoner's Windows branch, 02/20/2014](https://github.com/richstoner/pupil/tree/windows) and read his [installation instructions](https://github.com/richstoner/pupil/blob/windows/win7notes.md)

-------------------------------------------------

## Install Dependencies
Many thanks to Hector Palada for his work on getting Pupil up and running on Windows 8 (64 bit). Here are his notes on the installation process. For discussion or questions on Windows installation head over to the [Pupil Google Group][google-group].

### Install Python 
Version 2.7.3 (either 64 or 32 bit depending on your system architecture)

* 64-bit: [python-2.7.3.amd64.msi](http://www.python.org/ftp/python/2.7.3/python-2.7.3.amd64.msi)
* 32-bit: [python-2.7.3.msi](http://www.python.org/ftp/python/2.7.3/python-2.7.3.msi)
* You should also install [7-zip](http://www.7-zip.org/download.html) for extraction purposes.

### SciPy PyOpenGL ...
Download and install the following packages 
(thanks to Christoph Gohlke for creating and sharing these packages)

(since *.whl packages are more readily available, with Python v > 2.7.9, use the command line as follows: "pip install [PACKAGE_NAME]")

[SciPy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
* 64-bit: scipy-0.11.0.win-amd64-py2.7.‌exe
* 32-bit: scipy-0.11.0.win32-py2.7.‌exe

[PyOpenGL](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl)
* 64-bit: PyOpenGL-3.0.2.win-amd64-py2.7.‌exe
* 32-bit: PyOpenGL-3.0.2.win32-py2.7.‌exe

[PyAudio](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio)
*Note* - this dependency is not required (optional).
* 64-bit: PyAudio?-0.2.7.win-amd64-py2.7.‌exe
* 32-bit: PyAudio?-0.2.7.win32-py2.7.‌exe

[Numpy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
* 64-bit: numpy-MKL-1.7.1rc1.win-amd64-py2.7.‌exe
* 32-bit: numpy-MKL-1.7.1rc1.win32-py2.7.‌exe

[OpenCV](http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv)
* 64-bit: opencv-python-2.4.4.win-amd64-py2.7.‌exe
* 32-bit: opencv-python-2.4.4.win32-py2.7.‌exe

For more recent versions of pupil (with pupil server), add:

[zmq](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyzmq)
* 64-bit: pyzmq‑14.5.0‑cp27‑none‑win_amd64.whl
* 32-bit: pyzmq‑14.5.0‑cp27‑none‑win32.whl

### Install FFMPEG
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
          
### Install AntTweakBar
Download and unzip https://sourceforge.net/projects/anttweakbar/files/latest/download?source=dlp AntTweakBar. 
Go to the `lib` subfolder...
 
* 64-bit:      
  * Copy `AntTweakBar64.dll` and `AntTweakBar64.lib` to `C:\Windows\System32\`
  * Within the System32 folder, right click on the `cmd` application and Run as Administrator
  * Type the following into the command prompt:
      ```shell
      cd C:\Windows\System32
      regsvr32 AntTweakBar64.dll
      ```
     _Disregard any error messages._  
 
* 32-bit:      
  * Copy `AntTweakBar.dll` and `AntTweakBar.lib` to `C:\Windows\System32\`
  * Within the System32 folder, right click on the `cmd` application and Run as Administrator
  * Type the following into the command prompt:
       ```shell
       cd  C:\Windows\System32
       regsvr32 AntTweakBar.dll
       ```
       _Disregard any error messages._  

### Install GLFW. 

* 64-bit:      
 * Download http://sourceforge.net/projects/glfw/files/glfw/3.0.3/glfw-3.0.3.bin.WIN64.zip/download.
 * Unzip and go to the `llib-mingw` folder. 
 * Copy all files to `C:\Windows\System32\`
 * Within the System32 folder, right click on the `cmd` application and Run as Administrator
 * Type the following into the command prompt:
    ```shell
    cd  C:\Windows\System32
    regsvr32 GLFW.dll
    ```
    _Disregard any error messages._  
 
* 32-bit:      
 * Download http://sourceforge.net/projects/glfw/files/glfw/3.0.3/glfw-3.0.3.bin.WIN32.zip/download.
 * Unzip and go to the `llib-mingw` folder. 
 * Copy all files to `C:\Windows\System32\`
 * Within the System32 folder, right click on the `cmd` application and Run as Administrator
 * Type the following into the command prompt:
    ```shell
    cd  C:\Windows\System32
    regsvr32 GLFW.dll
    ```
    _Disregard any error messages._   


### Install GCC
Download and install a gcc toolchain for windows [http://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/tdm-gcc-webdl.exe/download](http://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/tdm-gcc-webdl.exe/download). Use all the default settings.
  * Open `C:\MinGW\bin\` and copy/rename `mingw32-make` to `make`
  * If you have the folder do the same in `C:\MinGW64\bin\`


### Install Git & clone Pupil Source Code
Download and install [Git](http://git-scm.com/download/win). This enables you to download and update the Pupil source code. 
  * Open the Git GUI application, and select `Clone Existing Repository`. 
  * Specify the source location as: 'http://github.com/pupil-labs/pupil'
  * Select a destination and add `/pupil/` to the end of the directory (e.g. `C:/Users/hdp/Downloads/pupil/`)
  * Click on `Clone`.


### _This step is required for 64-bit._
  * Open pupil/pupil_src/shared_modules/atb/raw.py
  * Change line 27 to `name = ctypes.util.find_library( "AntTweakBar64")`


## Run Pupil!
in the command prompt (CMD):

    cd path_to_pupil_folder/Capture
    main.py


[google-group]: http://groups.google.com/group/pupil-discuss