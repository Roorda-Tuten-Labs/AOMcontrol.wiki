
An example experiment called Perimetry.m is included in this distribution. This is a very basic example that will present stimuli at four offset locations and measure thresholds there with an adaptive staircase procedure. Two staircases are run for each location. This example has been extensively documented and is a good place to start getting familiar with how the experiments are designed.

## Basic steps:

### Setting up an experiment

#### CFG structure.

A CFG file contains parameters that are specific to the experiment being run. They may include subject IDs, stimulus intensities, TCA offsets, etc. A CFG file associated with each experiment is typically saved in a mat file located in the [Experiments](https://github.com/RoordaLab/AOMcontrol/tree/master/Experiments) directory.

In the Perimetry example we load the CFG mat file and open a GUI to collect additional user input via:

```
CFG = perimetry_CFG_gui();
```
Typically this will load a gui such as this:

[[images/Config_window.png]]

The fields in CFG will then be used throughout the experiment to tailor the stimuli as directed by the user.

#### Selecting target locations.

A simple gui for selecting target locations is included in the [AOVIS_toolbox](https://github.com/RoordaLab/AOVIS_toolbox). If this toolbox is installed on your Matlab path, the Perimetry code will call that function and ask for a video to generate a selection image. If a sufficiently stable video was recorded, then the program will create a cross hair on the stabilized reference image and the user can select as many locations as desired.

```
[stim_offsets_xy, X_cross_loc, Y_cross_loc] = cone_select.main_gui(tca_green, VideoParams.rootfolder, CFG);
```

#### Correcting for TCA.

[aom.apply_TCA_offsets_to_locs()](https://github.com/RoordaLab/AOMcontrol/blob/master/%2Baom/apply_TCA_offsets_to_locs.m)

```
[aom2offx_mat, aom2offy_mat] = aom.apply_TCA_offsets_to_locs(...
    tca_green(1, :), cross_xy, stim_offsets_xy, ...
    length(Mov.aom2seq), CFG.system);
```

#### Initializing an experiment.

After setting up the CFG and other experimental specific parameters, we need to execute some basic commands to establish a connection with ICANDI and load some default values. These commands are common to all experiments (as far as we are aware) and have been collected into a function, [exp.initialize()](https://github.com/RoordaLab/AOMcontrol/blob/master/%2Bexp/initialize.m), which can be called in a single line.
```
[hAomControl, aom_fig_handle] = exp.initialize(CFG, fext);
```

#### Updating [Mov structure](https://github.com/RoordaLab/AOMcontrol/wiki/Parameter-structures#mov-structure)

```
Mov = aom.generate_mov(CFG);
Mov.dir = StimParams.stimpath;
Mov.suppress = 0;
Mov.pfx = StimParams.fprefix;
```

#### Generating stimuli 

[stim.createStimulus()](https://github.com/RoordaLab/AOMcontrol/blob/master/%2Bstim/createStimulus.m)

```matlab
stim.createStimulus(CFG.stimsize, CFG.stimshape, 1, 'buf');
```

### Experiment loop

At this point we are ready to begin the experiment. The basic logic of the loop is to wait for user input, then display a stimulus, collect more user input and then update the stimulus parameters before the next stimulus.


#### Loading new stimulus files into the GPU buffer.

[Parse_Load_Buffers()](https://github.com/RoordaLab/AOMcontrol/blob/master/Parse_Load_Buffers.m) is a critical function. It must be called at the correct time or your stimuli will not be delivered correctly.

Parse takes only one input called `parseon`:

`parseon`=1 loads default settings. This is called in exp.initialize and should be called at the beginning of each experiment. 
`parseon`=0 loads buffers specified in StimParams. This function should be called after a new stimulus was written so that the bmp or buf files are loaded into memory. The relevant fields in StimParams are stimpath, fprefix,  sframe, eframe and fext. The function will load all files in the stimpath with the prefix, frame numbers and fext according to the values passed in each field. sframe = start frame (e.g. 2), eframe = end frame (e.g. 4). The function would the load files with the correct prefix (e.g. frame) and ext (i.e. bmp or buf) between 2 and 4, inclusive.


#### Updating AOMcontrol gui

```
message = ['Off - Experiment Aborted - Trial ' num2str(trial) ' of ' num2str(CFG.ntrials * 4)];
set(aom_fig_handle.aom1_state, 'String', message);
```

#### PlayMovie()

After the stimulus parameters have been updated and you are ready to deliver the next stimulus the final step is to call [PlayMovie()](https://github.com/RoordaLab/AOMcontrol/blob/master/PlayMovie.m). This will function will communicate your parameters to ICANDI and deliver the stimulus.

#### Collecting user input

### Other considerations

#### Tracking in IR and stimulating in green or red

**tl;dr** The IR stimulus must be at least as large as the green or red stimulus.

Things to consider when stimulating in a wavelength that is not being used for imaging:

1. Chromatic aberration.
2. How stimulus locations are predicted in ICANDI.

The implications of the later may not be immediately obvious. ICANDI uses the image and the stimulus size of the IR channel when making a prediction about where to put a stimulus. If the green or red stimulus is larger than the one in IR, ICANDI will only make a prediction for a portion of the green/red stimulus. This situation can lead to very poorly rendered stimuli, i.e. a vertical line will not necessarily be drawn as a vertical line, particularly when the green/red stimulus is larger than 64x64 pixels (see below). *Thus, it is critical that the IR stimulus be at least as large as the green/red.*

To avoid such a situation, stimulus creation functions in [+stim](https://github.com/RoordaLab/AOMcontrol/tree/master/%2Bstim) will dynamically change the size of the IR image to accommodate the size of your green stimulus (not currently implemented for red). If the green stimulus is larger than 9x9 pixels, the IR stimulus will be buffered with ones. In other words, a 9x9 decrement will be drawn within a larger frame of ones so that the decrement will remain 9x9 and the outer edge will still have light for forming an image of the retina.

Lastly, it is worth nothing here that for stimuli larger than 64 pixels, ICANDI breaks the stimulus into multiple strips and makes predictions of where to place each strip independently. This feature is meant to improve the rendering of large stimuli, but as described above, it can lead to complications if you are not aware of it. (*Note:* The implementation of this algorithm may change on the new 605 FPGA boards, so stay tuned.)


#### Linearity of AOM output: buf vs bmp vs Mov.aom1pow

#### Best practices

AOM1 or AOM2 offsets vs AOM0 location (loc).
