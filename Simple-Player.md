Simple Player is a collection of concise visualization scripts that you can use to view Pupil recordings and export videos with visualizations.  The scripts demonstrate different ways of visualizing the gaze of the user.

Simple player scripts can be run from the terminal, but in order to run the scripts you will have to [install some dependencies](Setup#installing-dependencies) – `numpy` and `OpenCV`.  

There is a Simple Player bundled app for MacOS from [v0.3.5][simple-player-app], which will be replaced soon by [[Pupil Player]].    

## Using Simple Player App (MacOS only)
Simple Player bundled app is a minimalistic app made so that you can quickly view results from Pupil Capture.  Here's how you use it:

* [Download][simple-player-app] & install Pupil Simple Player
* Drag a recording folder onto the app (the one that contains files like `world.avi`)
* The app will start and playback your recording
* A new video with overlay will be saved in the recording directory

## Using Simple Player Scripts
First, make sure that you have all dependencies.  If you installed from source, then you're already set.  You can run Simple Player scripts from the terminal.

    cd /dir-where-pupil-lives/pupil/pupil_src/simple_player
    python name_of_simple_player_script.py /dir/to/recording/001

This will launch a window and show your recording with the visualization.  If you want to save a video, you just have to change `save_video = False` to `save_video = True`.

    save_video = True

This will save a file called `world_viz.avi` within the data folder you supplied.

## Visualization Types
Take a look at [this demo video][yt-simple-player] for different Simple Player visualizations. 


[simple-player-app]: (https://github.com/pupil-labs/pupil/releases/tag/v0.3.5)
[yt-simple-player]: (http://youtu.be/P2c4h5d8BEA)