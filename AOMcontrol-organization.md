#### Basics

The AOMcontrol gui:

[[images/AOMcontrol_gui.png]]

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

* The main program files are contained in the highest level directory ``AOMcontrol``. 
* The directory ``BMP_files`` contains a database of commonly used BMP files. In general, no new files should be added to this directory.
* When a new BMP or BUF file is to be created during an experiment, it should be saved in the ``tempStimulus`` directory and deleted at the conclusion of the experiment. 
* Scripts for running experiments are saved in the ``Experiments`` directory. 
* The directories beginning with ``+`` contain functions commonly used during experiments. These methods were added to simplify experiment scripts and reduce the amount of redundant code.
