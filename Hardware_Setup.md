EGI NetStation Manuals: 
Audio/Visual Device Technical Manual: <br>
https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view



## Overall Layout: 
Hardware layout comprises of three main components: 
    * NetStation computer (green dotted area)
    * PsychoPy/stimulus computer (black dotted area)
    * Photocell/av device (orange dotted area)

Screenshot below is modified version to match our current lab setting. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/hardwarelayout.png)
<br><br>
Original image can be found in [EGI Audio/Visual Device Technical Manual](https://drive.google.com/file/d/0B388xdH0Vxl2VUxEWVRHMzFKUlk/view). 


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