Related Manual: [NetStation Acquisition Technical Manual](https://drive.google.com/file/d/0B388xdH0Vxl2eWw5YzAydVBrMms/view)

## Overview

Now that PsychoPy is installed and hardware is properly setup, we need to configure acquisition setup in NetStation to let it know what to measure, process, command what to do, and etc. This is done through NetStation's workbench setting. Depending on the type of EEG experiment, you will have different workbench configuration, and here we will learn how to configure it to our basic PsychoPy experiment, which involves visual stimuli, sound, and photocell. 

In the lab, the acquisition setup is already configured as **PsychoPy EEG**. When launching a new session, you can simply load this setup. If you are starting from ground, see below. 


## Workbench Grid, Devices, and Cables

Workbench is a grid of cells like below. You start with a blank grid, and the idea is that you place one device for each cell. Then you connect the different devices by dragging the cables from output to input jack from one device to another. Notice depending on the type of device, a device may have or not have input (depicted left side of device) and output (depicted right side of device) jacks. For example, data source device types will not have inputs because it will be the starting point in our configuration. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_grid.png)
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_device.png)
<br><br>
\*\*The general workflow in the workbench is depicted by the red arrow. NetStation expects to start devices from left to right, from top to bottom. So when placing the device in each cell, keep this in mind. The description of each cable color is below from manual. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_cable.png)
<br><br>
Note that the core components of reading EEG involve source, display, and recorder devices, while because we are connecting PsychoPy from one computer to the NetStation computer, we also want to use the **Multi-Port ECI** device, which basically lets NetStation read in event info from PsychoPy. 

## Configuring<a href='#acquisition' id='acquisition' class='anchor' aria-hidden='true'></a>

### 1. Open NetStation. Navigate: Customization > Acquisition Setup
  - This will open a new blank setup grid 

### 2. Layout the devices as below
  - Because the lab has Net Amps 300, choose the source device accordingly. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_1.png)
<br><br>

### 3. Connect the devices by dragging the cables 
  - When a cable jack has more than two cables connected, you need to drag from bottom to top. Dragging the cable from top to bottom won't work. 
You should have something like this: 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_2.png)
<br><br>
Now we need to configure ECI device specifically. 

### 4. Configuring Multiport ECI
  1. Click on the center hand icon in the **STIMULATOR, Multi-Port ECI device** 
  2. This will display the ECI panel with default IP Address 
  3. Note the IP Address should match the one configured earlier in [Hardware Setup](https://github.com/vucml/psychopynetstation/wiki/Hardware_Setup#ethernet)
  4. For port number, use the default 55513
  5. Click **Configure**
  6. Change to match the image as shown below 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_eci.png)
<br><br>
Completing this part should allow PsychoPy to send event tags to NetStation. For runthrough, see [Sending Events & Timing Check](https://github.com/vucml/psychopynetstation/wiki/Sending_Events_and_Timing_Check).

### 5. Configuring DIN/photocell<a href='#nsavsetup' id='nsavsetup' class='anchor' aria-hidden='true'></a>

  1. From NetStation top menu bar, go to **Panels** > **Digital Input Controls** 
  2. Digital Input Controls panel should show up. If the panel is collapsed, click on the arrow to expand
  3. In **Source** tab, make sure **EGI Response Pad** is selected <br>
    - If you select **TTL**, this measures color contrast from white to black 
  4. Go to **Events** tab, click on **Single Channel**
  5. In the input part, click on third square from the right, which is 3
    - Note this DIN3 is in accordance with the previous [DIN/photocell setup](https://github.com/vucml/psychopynetstation/wiki/Hardware_Setup#avsetup). 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/workbench_din.png)
<br><br>

### Optional: Select panel views 
  - Before saving the current acquisition setup, you can open/close panels, and size them to be properly displayed on the screen 
  - Once it's saved, the current view will be launched for new sessions 

### 6. Saving acquisition setup 
  - From NetStation top menu bar, go to **File** > **Save Acquisition Setup** 

### 7. Saving to session list 
  1. Go back to NetStation startup page
  2. Choose Customization > Session Template 
  3. From the new window, scroll to find your newly saved acquisition template 
  4. Fill in **Assign Template Name**, check startup options, and click **Save Session Template**

<br>

#### Now you should see your newly created acquisition setup from the session list. 
Thus far, you have completed hardware and software setup. As long as you have proper code, you should be able to send events from PsychoPy to NetStation.


#### [Go Next > [Basic Tests](Basic_Tests)

#### [Go to Top](https://github.com/vucml/psychopynetstation/wiki/NetStation_Setup)
