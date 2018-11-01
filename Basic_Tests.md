Now that you have hardware and software part setup, we can try running simple basic tasks to make sure that: 
  1. PsychoPy can send events to NetStation [[Sending Events](Sending_Events)]
  2. AV device can send signals to NetStation [[Photocell & DINs](Photocell_and_DIN)]

Both 1 and 2 do not require actual cap to be connected to amplifier. We just want to check that signals can get through from PsychoPy computer to NetStation computer.

After completing 1 and 2, you can try running a [full basic task](Full_Basic_EEG) (using [pyns_exp.py](https://github.com/vucml/psychopynetstation/blob/master/pyns_exp.py)) that makes subject with cap perform basic eye blinks, look at different directions, and open/close eyes. It also tests sending events, photocell/DIN, NetStation recording, and timing are all good. If you haven't tried 1 and 2, it is recommended to do those first. 


#### [Go Next > Sending Events & Timing Check](Sending_Events_and_Timing_Check)