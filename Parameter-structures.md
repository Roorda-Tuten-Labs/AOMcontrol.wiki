The core functionality of AOMcontrol is built around a four parameter structures that ultimately control the AOMs. The parameters are sent either to ICANDI or the FPGA board via ICANDI. AOMcontrol exposes those parameters to the user and by updating them during an experiment, the behavior of the system can be adapted to the needs of the experiment. Therefore, understanding the role of each parameter structure and when it should be updated is critical to successfully implementing a psychophysical routine.

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into four structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**, **Mov**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

#### StimParams

#### SYSPARAMS

#### VideoParams

#### Mov structure

The **Mov** structure controls the sequence of image files to be displayed in each of the stimulus channels.
