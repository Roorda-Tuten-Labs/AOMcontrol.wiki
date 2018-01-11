AOMcontrol is a program for running vision experiments in a custom built AOSLO. 

The goal of AOMcontrol is to provide a simple MATLAB interface that allows the user to design experiments in a manner similar to a CRT monitor.

### Organization

#### File organization

The file structure of AOMcontrol is as follows: 

```
AOMcontrol
    BMP_files
    Experiments
    tempStimulus
    +exp
    +stim
    +aom
```

The main program files are contained in the highest level directory ``AOMcontrol``. The directory ``BMP_files`` contains a database of commonly used BMP files. In general, no new files should be added to this directory. When a new BMP or BUF file is to be created during an experiment, it should be saved in the ``tempStimulus`` directory and deleted at the conclusion of the experiment. Scripts for running experiments are saved in the ``Experiments`` directory. Finally, the directories beginning with ``+`` contain functions commonly used during experiments. These methods were added to simplify experiment scripts and reduce the amount of redundant code.

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into three structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

`StimParams` 
`SYSPARAMS`
`VideoParams`

### Mov structure

The closest AOMcontrol comes to mimicking a program that controls a CRT monitor is with the **Mov** structure, which controls the sequence of image files to be displayed in each of the stimulus channels.

### Designing experiments

An example experiment called Perimetry.m is included in this distribution. This is a very basic example that will present stimuli at four offset locations and measure thresholds there with an adaptive staircase procedure. Two staircases are run for each location. This example has been extensively documented and is a good place to start getting familiar with how the experiments are designed.

#### Critical steps:

##### Initializing an experiment.

##### Generating stimuli and updating Mov structure

##### Parse_Load_Buffer()

##### Updating AOMcontrol gui

##### PlayMovie()

#### Linearity of AOM output: buf vs bmp vs Mov.aom1pow

### Online versus Offline mode

### Versions, releases

### Platform independence

AOMcontrol was written for a Windows based system with custom hardware. The code has been modified so that it will now run in offline mode (not connected to an AOSLO) on any system (Windows, Mac or Linux).

### Issue tracking

Issues, bugs and feature requests should be logged in the [Issues tab](https://github.com/RoordaLab/AOMcontrol/issues).

### Contributing

Those wishing to make changes to the code should download the repository with git and submit a [pull request](https://help.github.com/articles/about-pull-requests/).
