#### Basics

From the command line run ```AOMcontrol```. This will prompt a series of dialogue boxes.

##### 1. Indicate whether you are connected to an AOSLO.

[[images/AOMcontrol_Online_vs_Offline.png]]

Offline mode is provided to test experiments when not connected to an AOSLO. 

##### 2. FPGA warning.

If you answered yes to the first question you will be prompted with a second dialogue box warning you that your FPGA must be running before proceeding.

[[images/warning_window.png]]

If you accidentally answered yes to question 1 are not actually connected to an AOSLO/FPGA board, you will see a series error messages when you press 'ok'. Just run the ```AOMcontrol``` command again and select the correct option.

#### 3. The AOMcontrol gui:

[[images/AOMcontrol_gui.png]]

This is the main gui from which you will run your experiments.

##### Loading image files

##### Loading experiments

##### The simulator window

##### TCA button

##### Pupil tracking button

##### H/V offsets and uW power sliders

#### File organization

AOMcontrol code is organized as follows: 

```
AOMcontrol
    BMP_files
    Experiments
    tempStimulus
    +exp
    +stim
    +aom
```

* The main program files are contained in the highest level directory ``AOMcontrol``. 
* The directory ``BMP_files`` contains a database of commonly used BMP files. In general, no new files should be added to this directory.
* When a new BMP or BUF file is to be created during an experiment, it should be saved in the ``tempStimulus`` directory and deleted at the conclusion of the experiment. 
* Scripts for running experiments are saved in the ``Experiments`` directory. 
* The directories beginning with ``+`` contain functions commonly used during experiments. These methods were added to simplify experiment scripts and reduce the amount of redundant code.
