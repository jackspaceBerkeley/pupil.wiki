<img align="left" height="150" src="media/icons/Pupil_Logo_wiki-03.png"> 
<br>
<br>
If you have a choice we recommend the OS's in this order: Linux, Mac, Windows. Pupil is equally well supported on Mac and Linux but getting Pupil running on Linux is the most convenient. Windows is supported through the user community, and not all features are available on Windows yet.

## Two Flavors of Pupil Software
Once you have a Pupil Headset all you need to do is install the Pupil bundled app on a computer running Linux, MacOS, or Windows. If you are a normal user we recommend this option.

### Getting the Pupil App
If you want to just use Pupil Software and don't need to make changes to the source code, you can download and run our latest standalone Pupil app bundles from our [release page](http://github.com/pupil-labs/pupil/releases). Follow the instructions there. Its dead simple. No need to read anything below this line.

We always work on new stuff so make sure to visit the [release page](http://github.com/pupil-labs/pupil/releases) frequently to get the latest features!

Please note that we currently do not bundle a windows version of Pupil. You can, however run Pupil from source (installing Ubuntu alongside Windows is much faster and simpler though).

### Running Pupil from Source:
Pupil is a prototype and will continue to be in active development. If you plan to make changes to Pupil, want to see how it works, you can checkout our source, install all dependencies and run pupil source directly using Python.

##### Installing Dependencies

* [Linux](Dependencies-Installation-Linux) step-by-step instructions for recent Ubuntu distros
* [MacOS](Dependencies-Installation-MacOS) step-by-step instructions for MacOS 10.8
* [Windows](Dependencies-Installation-Windows) step-by-step instructions for Windows

##### Download and Run Pupil Source Code
Once you have all dependencies your 99% done. Now, all you have to do check out out the Pupil code repository by using GIT:

    check out the source code:
    cd the_folder_you_want_PUPIL_in
    git clone https://code.google.com/p/pupil/ 

To run Pupil Capture:
Since this is not a App there is no Icon to click, instead: 
    cd the_folder_you_cloned_PUPIL_into/pupil_src/capture
    python main.py

## Update Pupil Software
depending on how you run Pupil, updating happens like so:

### Pupil App
Download and install the latest App bundle from the [release page](http://github.com/pupil-labs/pupil/releases)

### Pupil from Source
You can update to the latest version of Pupil simply by running these git commands in terminal:

    cd your_pupil_folder
    git stash (delete changes you may have made to the code. Your data folders are save!)
    git clean -f -d 
    git pull