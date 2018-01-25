AOMcontrol is built around four parameter structures that ultimately control the physical AOMs. During an experiment, the parameters are sent on the fly to either ICANDI or the FPGA board via ICANDI in order to update the behavior of the system. *Therefore, understanding the role of each parameter structure and when it should be updated is critical to successfully implementing a psychophysical routine.*

#### Parameter organization within an AOMcontrol experiment

The parameters for controlling stimuli are organized into four structures with self explanatory names (**StimParams**, **SYSPARAMS**, **VideoParams**, **Mov**). However, properly setting the fields in each structure to produce the desired behavior is not always entirely straight forward.

#### StimParams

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

           aoms_enable: [4×1 double]
               rasterV: 512
               rasterH: 512
           aompowerLvl: [1 1 1 0]
            aomuWPower: [1 1 1 0]
            realsystem: 0
                  loop: 1
            aoms_state: [1 1 1 0]
           aom_pow_sel: 0
               sysmode: 3
              tracking: 1
           aomoffshsel: 1
           aomoffsvsel: 1
                 board: 'f'
            netcommobj: 0
                system: 4
          PupilTracker: 0
         PupilDuration: 0
       PupilSavingPath: 'D:/Video_Folder/20076R/1_24_2018_16_55_30/20076R\'
             PupilTCAx: -10000
             PupilTCAy: -10000
    PupilTCACorrection: 0

#### VideoParams

     rootfolder: String. E.g. 'D:/Video_Folder'
    videofolder: String. E.g. 'D:/Video_Folder/20076R/1_25_2018_11_26_59/'
      vidprefix: String. E.g. '20076R'
       videodur: Video duration in seconds (int). Default=1.
      vidrecord: Switch on video recording (1) or not (0).
        vidname: String. Name of video. E.g. '20076R_020'
         record: Unclear how this is different from vidrecord. Default=0.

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

