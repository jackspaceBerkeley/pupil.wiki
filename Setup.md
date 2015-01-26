<img align="left" height="150" src="media/icons/Pupil_Logo_wiki-03.png"> 
<br>
<br>
Once you have a Pupil Headset all you need to do is install the Pupil bundled app on a computer running Linux, MacOS, or Windows. There are two ways to get up and running with Pupil.
<br>
<br>
<br>
* Normal users -- [Get the Pupil App](#get-pupil-app).  
* Developers, tinkerers, über-nerds! -- [run Pupil from the source](#run-from-source).

A quick note on operating systems -- If you have a choice we recommend the OS's in this order: Linux, Mac (10.8 and above), Windows. Pupil is equally well supported on Mac and Linux. Getting Pupil running on Linux is the most convenient. Bundles are not supported on MacOS 10.7 - please upgrade to 10.8 or above. Windows is supported through the user community, and currently not all features are available.

## Minimum Hardware Specs
We are able to make recordings with Pupil Capture on a 2010 11inch Macbook Air. The CPU of our test machine is a Intel Core2Duo SU9400 - this means that Pupil should run on any "i" type intel processor now.

This test was done using Linux, we know that some internals on MacOS are slightly less efficient so you may need a little bit more steam if you run MacOS (any recent Mac will do fine though.) 

### A note on USB controllers
For Windows and Mac you will need two USB controllers, most laptops have two but some do not. For Linux you can modify the driver to allow using one controller. You can even attach your Pupil headset to a single USB plug using a hub. Just follow [UVC Bandwidth Patch Guide](Linux-UVC-Bandwidth).
 

<a name="get-pupil-app" />
## Get the Pupil App
If you want to use Pupil Software and don't need to make changes to the source code, you can download and run our latest standalone Pupil app bundles from our [release page][release-page]. Follow the instructions written on the release page. Its dead simple. *No need to read anything below this line.*

We are always working on new features, fixing bugs, and making improvements so make sure to visit the [release page][release-page] frequently to get the latest!

Please note that we currently *do not* bundle a Windows version of Pupil. You can, run Pupil from source.  However, we think that installing Ubuntu alongside Windows is much easier and faster. [Get in touch](Contact) if you want to work on bundling Pupil for Windows.  

<a name="run-from-source" />
## Running Pupil from Source
Pupil is a prototype and will continue to be in active development. If you plan to make changes to Pupil, want to see how it works, [make a fork][fork], install all dependencies and run Pupil source directly with Python.

### Installing Dependencies
* [Linux](Dependencies-Installation-Linux-14.xx) step-by-step instructions for recent Ubuntu distros
* [MacOS](Dependencies-Installation-MacOS) step-by-step instructions for MacOS 10.8+
* [Windows](Dependencies-Installation-Windows) step-by-step instructions for Windows

### Download and Run Pupil Source Code
Once you have all dependencies installed, you're 99% done. Now, all you have to do [fork][fork] the github repository.  Or, using the terminal you can clone the Pupil repository using `git`:

    cd /the_folder_where_Pupil_will_live/
    git clone https://github.com/pupil-labs/pupil.git

### Run Pupil Capture from Source
You're in development land now.  If you're running from the source, there will be no icon to click. So fire up the terminal, navigate to the cloned Pupil repository, and start Pupil using Python.

    cd /the_folder_where_Pupil_lives/pupil_src/capture
    python main.py

## Update Pupil Software
If you've got the **Pupil app bundle**, you can just go the the [release page][release-page] and download the most recent release.  No harm in having more than one release on your machine!  

If you're **running from the source**, fire up your terminal and use `git` to update to the latest version with these commands.

    cd your_pupil_folder
    git stash (This command will delete changes you may have made to the code. Don't worry, your data folders will be safe!)
    git clean -f -d 
    git pull


[release-page]: http://github.com/pupil-labs/pupil/releases
[fork]: https://github.com/pupil-labs/pupil/fork