
#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into three structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

`StimParams` 
`SYSPARAMS`
`VideoParams`

### Mov structure

The goal of AOMcontrol is to offer users an interface for designing AOSLO experiments that is similar to .. 

The closest AOMcontrol comes to mimicking a program that controls a CRT monitor is with the **Mov** structure, which controls the sequence of image files to be displayed in each of the stimulus channels.
