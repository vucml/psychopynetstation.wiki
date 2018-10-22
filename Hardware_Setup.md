EGI NetStation Manuals: 
Audio/Visual Device Technical Manual: <br>
https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view



## Overall Layout: 
Hardware layout comprises of three main components: 

  1. NetStation computer (green dotted area)
  2. PsychoPy/stimulus computer (black dotted area)
  3. Photocell/av device (orange dotted area)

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

  - Stim computer that will run behavioral experiments using PsychoPy. It connects to two monitors
  - One monitor is for experimenter use
  - The other monitor is placed in testing room for participants. Photocell is attached to this monitor. 
  - Keyboards and mouse are connected to both of the monitors 

In the lab, Acer monitor is inside the testing room. 

#### Connecting via Ethernet Cable 
There are two ways to connect NetStation computer and PsychoPy computer: 1. USB Port 2. Ethernet Cable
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



1. First check if you have Python 3.X installed on your device.
    
    - For Mac users, use spotlight to search for 'terminal'

    - For Windows users, open command prompt via Start>>Program Files>>Accessories>>Command Prompt

    - Once terminal is open, type: `python3`. If you have Python 3, the terminal will open Python with the installed version (ie. Python 3.5.2) and will be prompt with >> sign, waiting for your input. 

    - If you don't have Python 3 installed, you have the option of installing Python 3, or proceeding with the built-in (Python 2.7 for Macs). For Windows users, you will have to download Python. You can download Python here: https://www.python.org/downloads/

    
## Easy Install: 

1. Go to PsychoPy GitHub page, which shows all the latest release versions

  https://github.com/psychopy/psychopy/releases


2. Search for version 1.90.3. Because beta 3 is currently being released, you might have to scroll down to next page to find 1.90.3. Refer to screenshot below if you are confused. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/psychopyinstall.png)
<br><br>
    - For Mac users, download: **StandalonePsychoPy2_PY3-1.90.3-MacOS.dmg**

    - For Windows users, download: **StandalonePsychoPy2_PY3-1.90.3-win32.exe**

    - **NOTE:** If your device does not have Python 3.X installed, download **StandalonePsychoPy2-1.90.3** (without the "**PY3**" label)


3. Unpack the downloaded file, and install. If you have trouble installing, see [Troubleshooting](#troubleshooting) or please reach out to one of the lab manager/RAs with specific error code/message.
 
----
#### Brief explanation about the file names in the screenshot:

  **Standalone:** means it runs as a separate app that comes with all the necessary/useful packages. That's why the file is 200-300MBs compared to just PsychoPy itself which is only 13MB. 

  **PsychoPy2_:** refers to the current version, which is PsychoPy2. PsychoPy3 is available in beta version.

  **PY3:** means it uses Python 3.X version, if you have Python 3.X installed in your device. Mac devices have Python 2.7 built-in. If you are having errors downloading, download Python 2 version to see if it works. 
File without PY3: means it uses Python 2.X version. 


## Manual Install: 
PsychoPy can be buggy, and if you are having trouble launching the program, you can manually install PsychoPy, and you either need pip or Anaconda in order to do so. As of now, refer to PsychoPy's official page for instructions: [http://psychopy.org/installation.html](http://psychopy.org/installation.html)


## Troubleshooting: 
<a name="#troubleshooting"></a>If you installed PsychoPy as above, but does not work, first try installing both versions of PsychoPy 1.90.3 with Python 2 and Python 3. So far, we were able to circumvent any install problems with this. 

However, if problem persists, contact lab manager/RA or refer to: http://www.psychopy.org/troubleshooting.html