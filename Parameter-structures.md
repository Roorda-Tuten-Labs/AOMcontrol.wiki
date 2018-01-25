AOMcontrol is built around four parameter structures that ultimately control the physical AOMs. During an experiment, the parameters are sent on the fly to either ICANDI or the FPGA board via ICANDI in order to update the behavior of the system. *Therefore, understanding the role of each parameter structure and when it should be updated is critical to successfully implementing a psychophysical routine.*

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into four structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**, **Mov**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

#### StimParams

#### SYSPARAMS

#### VideoParams

#### Mov structure

The **Mov** structure controls the sequence of image files to be displayed in each of the stimulus channels.

##### Fields

    duration: Number of frames in trial (int).
     aom0seq: An array of ints (1xNframes) that specify which image should be displayed on each frame.
     aom0pow: An array of floats (1xNframes) ranging from 0-1 that will scale each frame.
    aom0locx: An array of pixel locations (1xNframes). Default is 0 which is the center of the scan.
    aom0locy: An array of pixel locations (1xNframes). Default is 0 which is the center of the scan.
     aom1seq: An array of ints (1xNframes) that specify which image should be displayed on each frame.
     aom1pow: An array of floats (1xNframes) ranging from 0-1 that will scale each frame.
    aom1offx: An array of ints (1xNframes) that specify the offset in x to display a stimulus.
    aom1offy: An array of ints (1xNframes) that specify the offset in y to display a stimulus.
     aom2seq: An array of ints (1xNframes) that specify which image should be displayed on each frame.
     aom2pow: An array of floats (1xNframes) ranging from 0-1 that will scale each frame.
    aom2offx: An array of ints (1xNframes) that specify the offset in x to display a stimulus.
    aom2offy: An array of ints (1xNframes) that specify the offset in y to display a stimulus.
     gainseq: Array of floats (-1 to 1) that control the tracking gain for each frame. Not clear if this works.
    angleseq: Unclear what this does.
    stimbeep: Array of booleans (1xNframes) to indicate a beep.
         frm: 1
         seq: ''
         dir: Stimulus directory. E.g. 'C:/Programs/AOMcontrol/tempStimulus/'
    suppress: Unknown. Default set to 0.
         pfx: The prefix that each frame will be named in tempStimulus. Default = 'frame'.
         msg: Message to display in AOMcontrol gui. E.g. 'Running Experiment - Trial 1 of 72'.

