![Pupil min/max settings](https://raw.githubusercontent.com/wiki/pupil-labs/pupil/media/screenshots/v04_player_offline_surface_heatmap.png)

## About
Pupil Player is the second tool you will you after Pupil Capture. It is a media and data visualizer at its core. You will use it to look at Pupil Capture recording. Visualize your data and export it. Features like the reference surface tracker found in Pupil Capture are also available here to do after the fact surface tracking.

## Starting Pupil Player
If you use the bundle (aka "downloaded ready-to-go app") just drag the recording directory (the triple digit one) onto the Player icon.

Check out [this video](http://youtu.be/qkqoo2oZyqI) for a demonstration of how to start the Pupil Capture bundle.

If you run from source do:
```shell
cd "path_to_pupil_dir/pupil_src/player"
python main.py "path/to/recording_directory"
```

## Using Pupil Player
This is similar to a video player check out all knobs and dials of the GUI. Pupil Player will **never** remove or overwrite any of your data gathered during capture.

## Export Video with Visualizations
Using the exporter you can save out videos. It will run  in the background and export your video with the current visualization settings. Please make sure that your exports have a good filename. 

## Plugins
Pupil Player uses the same Plugin framework found in Pupil Capture to add functionality. We implement all visualizations, marker tracking and the exporter using this structure. Very little (often none) work needs to be done to make a Capture Plugin work for the Pupil Player and vice versa. For more see the [developer guide](Developer-Guide/).