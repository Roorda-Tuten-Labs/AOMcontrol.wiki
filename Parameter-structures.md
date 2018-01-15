AOMcontrol is built around four parameter structures that ultimately control the physical AOMs. During an experiment, the parameters are sent on the fly to either ICANDI or the FPGA board via ICANDI in order to update the behavior of the system. *Therefore, understanding the role of each parameter structure and when it should be updated is critical to successfully implementing a psychophysical routine.*

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into four structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**, **Mov**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

#### StimParams

#### SYSPARAMS

#### VideoParams

#### Mov structure

The **Mov** structure controls the sequence of image files to be displayed in each of the stimulus channels.
