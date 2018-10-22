[PsychoPy's official download page](http://psychopy.org/installation.html) has more detailed information. Otherwise, see below for summary version and to setup according to our lab configuration.

## Pre Setup Install: 

1. First check if you have Python 3.X installed on your device.
    
    **A.** For Mac users, use spotlight to search for 'terminal'

    **A2.** For Windows users, open command prompt via Start>>Program Files>>Accessories>>Command Prompt

    **B.** Once terminal is open, type: `python3`. If you have Python 3, the terminal will open Python with the installed version (ie. Python 3.5.2) and will be prompt with >> sign, waiting for your input. 

    **C.** If you don't have Python 3 installed, you have the option of installing Python 3, or proceeding with the built-in (Python 2.7 for Macs). For Windows users, you will have to download Python. You can download Python here: https://www.python.org/downloads/

    
## Easy Install: 

2. Go to PsychoPy GitHub page, which shows all the latest release versions

  https://github.com/psychopy/psychopy/releases


3. Search for version 1.90.3. Because beta 3 is currently being released, you might have to scroll down to next page to find 1.90.3. Refer to screenshot below if you are confused. 
<br><br>
![](https://github.com/vucml/PsychoPyNetStation/blob/master/img/psychopyinstall.png)
<br><br>
  * For Mac users, choose: 
>**StandalonePsychoPy2_PY3-1.90.3-MacOS.dmg**

  * For Windows users, choose: 
>**StandalonePsychoPy2_PY3-1.90.3-win32.exe**

  * NOTE: If your device does not have Python 3.X installed, download **StandalonePsychoPy2-1.90.3** without the "**PY3**" label


3. Unpack the downloaded file, and follow the instructions. If you have trouble installing, please reach out to one of the lab manager/RAs with specific error code/message.

* If you do not have Python 3, you might face an error because PsychoPy_PY3 uses Python3. If you do not have Python 3.X or any Python installed in your device, refer to: https://www.python.org/downloads/
 
* Brief explanation about file names displayed on screenshot: 
  **Standalone:** means it runs as a separate app that comes with all the necessary/useful packages. That's why the file is 200-300MBs compared to just PsychoPy itself which is only 13MB. 

  **PsychoPy2_:** refers to the current version, which is PsychoPy2. PsychoPy3 is available in beta version.

  **PY3:** means it uses Python 3.X version, if you have Python 3.X installed in your device. Mac devices have Python 2.7 built-in. If you are having errors downloading, download Python 2 version to see if it works. 
File without PY3: means it uses Python 2.X version. 

## Manual Install: 
PsychoPy can be buggy, and if you are having trouble launching the program, you can manually install PsychoPy, and you either need pip or Anaconda in order to do so. As of now, refer to PsychoPy's official page for instructions: [http://psychopy.org/installation.html]([http://psychopy.org/installation.html])