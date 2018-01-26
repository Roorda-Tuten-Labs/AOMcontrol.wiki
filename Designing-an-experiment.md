
An example experiment called Perimetry.m is included in this distribution. This is a very basic example that will present stimuli at four offset locations and measure thresholds there with an adaptive staircase procedure. Two staircases are run for each location. This example has been extensively documented and is a good place to start getting familiar with how the experiments are designed.

#### Basic steps:

##### CFG structure.

A CFG file contains parameters that are specific to the experiment being run. They may include subject IDs, stimulus intensities, TCA offsets, etc. A CFG file associated with each experiment is typically saved in a mat file located in the [Experiments](https://github.com/RoordaLab/AOMcontrol/tree/master/Experiments) directory.

In the Perimetry example we load the CFG mat file and open a GUI to collect additional user input via:

```
CFG = perimetry_CFG_gui();
```
Typically this will load a gui such as this:

[[images/Config_window.png]]

The fields in CFG will then be used throughout the experiment to tailor the stimuli as directed by the user.

##### Selecting target locations.

##### Correcting for TCA.

[aom.apply_TCA_offsets_to_locs()](https://github.com/RoordaLab/AOMcontrol/blob/master/%2Baom/apply_TCA_offsets_to_locs.m)

```
[aom2offx_mat, aom2offy_mat] = aom.apply_TCA_offsets_to_locs(...
    tca_green(1, :), cross_xy, stim_offsets_xy, ...
    length(Mov.aom2seq), CFG.system);
```

##### Initializing an experiment.

After setting up the CFG and other experimental specific parameters, we need to execute some basic commands to establish a connection with ICANDI and load some default values. These commands are common to all experiments (as far as we are aware) and have been collected into a function, [exp.initialize()](https://github.com/RoordaLab/AOMcontrol/blob/master/%2Bexp/initialize.m), which can be called in a single line.
```
[hAomControl, aom_fig_handle] = exp.initialize(CFG, fext);
```

##### Generating stimuli 

##### Updating Mov structure

##### Parse_Load_Buffer()

##### Updating AOMcontrol gui

##### PlayMovie()

##### Collecting user input

#### Linearity of AOM output: buf vs bmp vs Mov.aom1pow

#### Best practices

AOM1 or AOM2 offsets vs AOM0 location (loc).
