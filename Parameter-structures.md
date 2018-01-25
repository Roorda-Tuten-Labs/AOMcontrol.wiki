AOMcontrol is built around four parameter structures that ultimately control the physical AOMs. During an experiment, the parameters are sent on the fly to either ICANDI or the FPGA board via ICANDI in order to update the behavior of the system. Therefore, understanding the role of each parameter structure and when it should be updated is critical to successfully implementing a psychophysical routine.

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into four structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**, **Mov**). Properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward. Below is a list of the fields in each structure and a brief description of how those parameters are used.

#### StimParams

StimParams tells ICANDI which files to load into buffer. The parameters of the [Mov](#Mov-structure) structure below will specify more details about how those image files should be displayed, e.g. the frame order, which AOM, xy position, etc.

After changes are made to StimParams, [Parse_Load_Buffer()](https://github.com/RoordaLab/AOMcontrol/wiki/Designing-an-experiment#parse_load_buffer)
 ([source code])(https://github.com/RoordaLab/AOMcontrol/blob/master/Parse_Load_Buffers.m) must be called (with the parseon flag set to 0).

###### StimParam fields:

              aomoffs: AOM offsets. This should not be used. Set to 3x2 matrix of zeros.
             filepath: Not entirely clear what this does.
             stimpath: Stimulus directory. E.g. 'C:/Programs/AOMcontrol/tempStimulus/'
                 fext: The extension that each frame will be named in tempStimulus. Default = 'bmp'.
       avireplaytimes: Unknown functionality. Default=2.
    avireplayinfinite: Unknown functionality. Default=0.
          wavfileplay: Unknown functionality. Default=0.
              wavfile: Unknown functionality.
              fprefix: The prefix that each frame will be named in tempStimulus. Default = 'frame'.
            fprefixes: A structure of prefixes. Not clear how this field should be set or used.
             findices: Unknown functionality. Default=2.
             mapfname: Unknown functionality. Default={}
               sframe: Lowest frame number that should be loaded from tempStimulus into AOM buffer. Default=2.
               eframe: Highest frame number that should be loaded from tempStimulus into AOM buffer. Default=4.
             seqfname: '5-20_sequence.seq'

#### SYSPARAMS

           aoms_enable: Not clear how this differs from aoms_state below.
               rasterV: Vertical raster size in pixels. Default=512.
               rasterH: Vertical raster size in pixels. Default=512.
           aompowerLvl: Set the maximum AOM power level for each AOM. 4x1 array of floats. Default=[1 1 1 0].
            aomuWPower: Not clear what this does or how it differs from the power above. Default=[1 1 1 0]
            realsystem: Indicate if AOSLO is running (1) or not (0).
                  loop: Not clear what this does. Default=1.
            aoms_state: Turn "on" (1) or "off" (0) AOMs. 4×1 array of boolean. E.g. [1 1 1 0].
           aom_pow_sel: Not clear what this does. Default=0.
               sysmode: Not clear what this does. Default=3
              tracking: Turn tracking on (1) or off (0).
           aomoffshsel: Horizontal AOM offset? Not clear what role this plays. Default=1.
           aomoffsvsel: Vertical AOM offset? Not clear what role this plays. Default=1.
                 board: Indicate which FPGA board is connected. Options 'm' or 'f'? Default 'f'.
            netcommobj: 0
                system: Not clear what this does. Default=4.

This structure additionally has the following fields which should only be set by pupil tracking code. Do not edit manually:
          PupilTracker: 0.
         PupilDuration: 0.
       PupilSavingPath: 'D:/Video_Folder/20076R/1_24_2018_16_55_30/20076R\'
             PupilTCAx: -10000
             PupilTCAy: -10000
    PupilTCACorrection: 0

#### VideoParams

VideoParams tells ICANDI how to name and where to save videos.

##### Fields in VideoParams:

     rootfolder: String. E.g. 'D:/Video_Folder'
    videofolder: String. E.g. 'D:/Video_Folder/20076R/1_25_2018_11_26_59/'
      vidprefix: String. E.g. '20076R'
       videodur: Video duration in seconds (int). Default=1.
      vidrecord: Switch on video recording (1) or not (0).
        vidname: String. Name of video. E.g. '20076R_020'
         record: Unclear how this is different from vidrecord. Default=0.

#### Mov structure

The **Mov** structure controls the sequence of image files to be displayed in each of the stimulus channels. 

During a typical experiment, the Mov structure will be updated before each trial to change the stimulus to be presented in some meaningful way. See [Designing an experiment](https://github.com/RoordaLab/AOMcontrol/wiki/Designing-an-experiment) for more information about how each of these fields work together to control the behavior of the AOMs.

##### Mov fields:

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

