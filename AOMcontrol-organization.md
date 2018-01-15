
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
