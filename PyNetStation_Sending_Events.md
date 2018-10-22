Using [PsychoPy](http://www.psychopy.org/), which is a Python-based open source application with graphic interface, one can build experiments with minimal lines of code. In addition, its standalone version comes with [egi module](http://www.psychopy.org/api/hardware/egi.html) that helps establish connection with EGI NetStation, which is a software for running EEG. With the egi module in PsychoPy, thi 


## Using PsychoPy and PyNetstation module to connect with EGI NetStation <br> 
(Example code from cfv-egi.py)

Summary of egi.simple commands with example codes from cfv file: 
<br>

### Importing and connecting to NetStation: 
```
# Setup for NetStation
import egi.simple as egi
ms_localtime = egi.ms_localtime # gives local time in ms 
ns = egi.Netstation() 
ns.connect('Enter IP Address', 55513) # Enter IP Address of NetStation machine/ Check on Multi-Port ECI Panel
ns.BeginSession()
ns.sync # Syncs the time between two machines 
ns.StartRecording()
```
<br>

### Sending events: 
Insert the code below (sync and send_event) whenever you want to send signal to NetStation. <br>
Note in ns.send_event, 'key', 'label', and 'description' must be in string format. <br>
`logging.data` is solely for saving logs in testing machine. <br>
See at end to see details of ns.send_event. 

```
# send to netstation
    ns.sync
    logging.data('Practice ' + str(ms_localtime()) + 'end of trial ' + str(trialnum) + ' | total frame duration: ' + str(frameN) + ' | correct? ' + str(key_resp_5.corr))
    ns.send_event(key='evt_', label="Practice", timestamp=egi.ms_localtime(), description="Any additional info in string", table={'Try#' : trialnum, 'resp' : key_resp_5.keys, 'corr' : key_resp_5.corr, 'ReaT' : key_resp_5.rt, 'durr' : frameN}, pad=False)
```
<br>

### Ending session and disconnecting: 

```
ns.StopRecording()

#ns.EndSession() # this quits out netstation so commented out

ns.disconnect
```

<br>

### From egi.simply:
```
def send_event(self, key, timestamp=None, label=None, description=None, table=None, pad=False):
        """
        Send an event ; note that before sending any events a sync() has to be called
        to make the sent events effective .
        Arguments:
        -- 'id' -- a four-character identifier of the event ;
        -- 'timestamp' -- the local time when event has happened, in milliseconds ;
                          note that the "clock" used to produce the timestamp should be the same
                          as for the sync() method, and, ideally,
                          should be obtained via a call to the same function ;
                          if 'timestamp' is None, a time.time() wrapper is used .
        -- 'label' -- a string with any additional information, up to 256 characters .
        -- 'description' -- more additional information can go here (same limit applies) .
        -- 'table' -- a standart Python dictionary, where keys are 4-byte identifiers,
                      not more than 256 in total ;
                      there are no special conditions on the values,
                      but the size of every value entry in bytes should not exceed 2 ^ 16 .
        Note A: due to peculiarity of the implementation, our particular version of NetStation
                was not able to record more than 2^15 events per session .
        Note B: it is *strongly* recommended to send as less data as possible .
        """
```
