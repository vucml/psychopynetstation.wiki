Related NetStation Manuals: 
Audio/Visual Device Technical Manual: <br>
https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view

NetStation Acquisition Technical Manual (pg 26): <br>
https://drive.google.com/file/d/0B388xdH0Vxl2eWw5YzAydVBrMms/view


## Overall Layout: 
Hardware layout comprises of three main components: 

  1. NetStation computer (green dotted area)
  2. PsychoPy/stimulus computer (black dotted area)
  3. Photocell/AV device (orange dotted area)

Screenshot below is modified version to match our current lab setting. The red letters represent core machine names and blue letters represent lab-specific device/monitors. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/hardwarelayout.png)
<br><br>
Original image can be found in [EGI Audio/Visual Device Technical Manual](https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view). 


### 1. NetStation Computer/SkyNet (green dotted area)
This part comprises of the main EEG tools. We have: 

  - **EEG sensor cap** connected to the arm/holder that lifts the sensor cable 
  - The **arm/holder** connects to the Net Amps 300 amplifier
  - **Net Amps 300** is connected to the **NetStation computer** via firewire cable 
  - Monitor shows the waveform from the EEG sensor cap

In the lab, EEG sensor cap, the arm holder, and amplifier are located in the testing room. 

### 2. PsychoPy/Stimulus Computer/C-3PO (black dotted area)
Key components: 

  - **Stim computer** that will run behavioral experiments using PsychoPy. It connects to two monitors
  - One monitor is for experimenter use
  - The other monitor is placed in testing room for participants. Photocell is attached to this monitor. 
  - Keyboards and mouse are connected to both of the monitors 

In the lab, Acer monitor is inside the testing room. 

#### Connecting via Ethernet Cable <a href='#ethernet' id='ethernet' class='anchor' aria-hidden='true'></a>
There are two ways to connect NetStation computer and PsychoPy computer: 

  1. USB Port & 2. Ethernet Cable

In the lab, C-3PO and SkyNet are connected directly via ethernet cable. See below for ethernet setup. 

1. Connect the two computers with ethernet cable directly (Not to router) 

2. In NetStation computer, go to System Preferences > Network. If step 1 is successful, you should see 'Ethernet' connected. Then change the following (Refer to screenshot):

![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/ethernetskynet.png)
<br>

  - Configure: Manually
  - IP Address: 10.0.0.42
  - Subnet Mask: 255.255.255.0
<br>
3. Now in PsychoPy computer, go to System Preferences > Network. Change as shown in screenshot: 

![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/ethernetc3po.png)
<br>

  - Configure: Manually
  - IP Address: 10.0.0.43
  - Subnet Mask: 255.255.255.0

\*\*Note that IP address above is different by 1. Also, make sure Firewalls are off in both computers. 


## 3. Photocell/AV Device<a href='#avsetup' id='avsetup' class='anchor' aria-hidden='true'></a>

The [EGI Audio/Visual Device Technical Manual](https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view) has detailed info about setting up AV device. Here, we will look at setting up photocell. For full photocell/AV device setup, see [Photocell and DIN](Photocell_DIN). 

Photocell setup is pretty simple.  

  1. Connect the AV device to digital pins 1-8 in Net Amps using the DIN patch cable
  2. Plug the power supply for AV device 
  3. Plug the photocell cable to 'Photocell' port on the AV device 
  4. Place the photocell on the stimuli screen 


#### [Go Next > NetStation Setup](NetStation_Setup)

#### [Go to Top](https://github.com/vucml/psychopynetstation/wiki/Hardware_Setup)