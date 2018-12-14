# Under construction ..

Involves filtering, segmentation, artifact detection, bad channel replacement, averaging, average referencing, baseline correction 

The info is summary/quick read of [NetStation Viewer and Waveform Tools Tutorial](https://drive.google.com/file/d/0B388xdH0Vxl2MmV5bkI3REdEWUk/view)

## Some Types of Noises 
The noises below will all be automatically processed through filtering in ERP derivation but are some good to knows. 

### Line Noise 
1. Electrical field is everywhere, and usually in the US, the activity field is 60Hz. Let's remove it by using the option: "filter: 60Hz Notch". Notice the waveforms become less jiggly. 

### Bad Channel 
During ERP derivation, 
Artifact Detection tool: eliminates bad channels 
Bad Channel Replacement tool: replaces those bad channels with data interpolated from the remaining channels 

### Eye Blinks
Eye blinks can be detected using "Montage: Eyes" to display the nodes specific to the eye movements. You can manually drag the area and label "eyeb" for eye blinks. 
This process will be automatized through automatic detection. 

## Overview of ERP Derivation Operations 

1. **Filtering**: traditional ERP research focuses on frequencies below 30-40 Hz (lowpass filter) and the 60Hz Notch can be ignored 

2. **Segmentation**: cutting data to segments that fall into different categories 

3. **Artifact Detection**: automatically detect and mark bad channels/segments

4. **Bad Channel Replacement**: replace the data in bad channels with data interpolated from the remaining channels (because of electrical volume conduction, channels in proximity to each other will have similar data). 

5. **Averaging**: come up with a single, averaged segment from all the cleaned data 

6. **Average Referencing**: rereferencing the data to an average of all the channels to minimize the influence of arbitrary recording reference channel on the data set 

7. **Baseline Correction**: establish baseline interval. For each channel, the average of all the samples within the baseline interval is subtracted from every sample in the segment

## Deriving ERP 

"Waveform Tools" (From menu, 'Tools' > 'Waveform Tools') has all the processes used for ERP derivation. Open it up. 




