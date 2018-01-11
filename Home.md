AOMcontrol is a program for running vision experiments in a custom built AOSLO. 

The goal of AOMcontrol is to provide a simple MATLAB interface that allows the user to design experiments in a manner similar to a CRT monitor.

### Organization

#### File organization:

```
AOMcontrol
    BMP_files
    Experiments
    tempStimulus
    +exp
    +stim
    +aom
```

#### Parameter organization within an AOMcontrol experiment.

The parameters for controlling stimuli are organized into three structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

`StimParams` 
`SYSPARAMS`
`VideoParams`

### Designing experiments

An example experiment called Perimetry.m is included in this distribution. This is a very basic example that will present stimuli at four offset locations and measure thresholds there with an adaptive staircase procedure. Two staircases are run for each location. This example has been extensively documented and is a good place to start getting familiar with how the experiments are designed.

#### Critical steps:

##### Parse_Load_Buffer()

##### Updating AOMcontrol gui.

##### PlayMovie()

#### Linearity of AOM output

##### buf vs bmp vs Mov.aomXpow

### Issue tracking

Issues, bugs and feature requests should be logged in the [Issues tab](https://github.com/RoordaLab/AOMcontrol/issues).

### Contributing

