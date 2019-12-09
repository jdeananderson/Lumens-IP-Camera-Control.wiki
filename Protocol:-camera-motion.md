Camera motion is controlled by passing actions to [vb.htm](https://github.com/jdeananderson/Lumens-IP-Camera-Control/wiki/Protocol:--htm-files#vbhtm).  Each action should receive a response of “OK” followed by the name of the action.  Multiple actions can be passed on one line, separated by an “&”.  For instance, it is possible to tell the camera in one HTML GET request to go to a preset, and then start panning right.  

## Pan & tilt

Moves the camera up, down, left, and right

|  **Function**  |  **Command** |  **Variable**  |  **Values**  |  **Comments**  |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Pan & Tilt </sub>|<sub> http://[camera ip]/vb.htm?[action]=1&_=[UTS] </sub>|<sub> [camera ip] </sub>|<sub> Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] </sub>|<sub> Current Unix time stamp </sub>|  |
|   |  |<sub> [action] </sub>|<sub> tiltupstart <sub>|<sub> Starts moving camera ‘up’ </sub>|
|   |  |  |<sub> tiltdownstart |<sub> Starts moving camera ‘down’ </sub>|
|   |  |  |<sub> panleftstart |<sub> Starts moving camera ‘left’ </sub>|
|   |  |  |<sub> panrightstart |<sub> Starts moving camera ‘right’ </sub>|
|   |  |  |<sub> panlefttiltup |<sub> Starts moving camera ‘left & up’</sub> |
|   |  |  |<sub> panrighttiltup |<sub> Starts moving camera ‘right & up’</sub> |
|   |  |  |<sub> panlefttiltdown |<sub> Starts moving camera ‘left & down’</sub> |
|   |  |  |<sub> panrighttiltdown |<sub> Starts moving camera ‘right & down’ </sub>|
|   |  |  |<sub> ptstop |<sub> Stops all camera motion</sub>|

#### Notes:

*   Returns:  “OK panrightstart” 
*   All pan and tilt commands will start the camera in motion in the specified direction until told to "ptstop".  
*   Send the move commands about 10 times a second or so.
*   There does not seem to be a way within the URL controls to change the pan or tilt speeds.

#### Example:
The following example would cause the camera at 192.168.2.137 to pan right until the stop command is given.  Remember that it is normal to send the PTZ "start" motion commands continually 10 times a second or so until the stop command is issued. This is not the case for the home or preset commands, just when specifying to start moving in a direction.

```
http://192.168.2.137/vb.htm?panrightstart=1&_=1574816874839<br/>
http://192.168.2.137/vb.htm?panrightstart=1&_=1574816874846<br/>
http://192.168.2.137/vb.htm?panrightstart=1&_=1574816874854<br/>
http://192.168.2.137/vb.htm?panrightstart=1&_=1574816874862<br/>
http://192.168.2.137/vb.htm?ptstop=1&_=1574816874870<br/>
```

## Zoom
Changes the zoom level of the camera lens


|<sub>  **Function** </sub>|<sub> **Command** </sub>|<sub> **Variable** </sub>|<sub> **Values**</sub> |<sub> **Comments** </sub>|
| :--- | :--- | :--- | :--- | :--- |
|<sub>  Zoom </sub>|<sub> http://[camera ip]/vb.htm?zoompositionfromindex=[zoomposition]&_=[UTS] </sub>|<sub> [camera ip]</sub> |<sub> Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] |<sub> Current Unix time stamp </sub>|  |
|   |  |<sub> [zoomposition]</sub> |<sub> 1 </sub>|<sub> Lowest zoom position </sub>|
|   |  |  | <sub>... </sub>|<sub> Ranges from 1 to 37 </sub>|
|   |  |  | <sub>37 </sub>|<sub> Highest zoom position</sub> |

#### Notes:

*   zoompositionfromindex returns “OK zoompositionfromindex “
*   The 37 zoom levels correspond to the “levels” of zoom as seen below.  So for example, a zoomposition of “1” is a 1x  zoom, and a zoomposition of “8” is a “1.7x” zoom.

[1,1.1,1.2,1.3,1.4,1.5,1.6,1.7,1.8,1.9,2,2.2,2.4,2.6,2.8,3,3.3,3.6,4,4.5,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]



*   There does not seem to be a way within the URL controls to change the zoom speed.

## Query current zoom level
Returns current zoom level of the camera


|<sub>  **Function**</sub> |<sub> **Command**</sub> |<sub> **Variable** </sub>|<sub> **Values** </sub>|<sub> **Comments**</sub> |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Query zoom position </sub>|<sub> http://[camera ip]/vb.htm?getzoompositon&_=[UTS] </sub>|<sub> [camera ip]</sub> |  |  |
|   |  |<sub> [UTS] </sub>|<sub> Current Unix time stamp </sub>|  |
|   |  |<sub> Returns: <br/>OK getzoompositon=[zoom level] <br/>from the camera </sub>|<sub> 1</sub> |<sub> Lowest “zoom level” queried </sub>|
|   |  |  | <sub>...</sub> | <sub>[zoom level] returned from camera ranges from 1 to 37 </sub>|
|   |  |  |<sub> 37 </sub>|<sub> Highest “zoom level” queried</sub> |


#### Notes:

*   Many camera settings may have changed after loading a preset, and it is preferred to load  ini.htm call to retrieve all camera settings into the UI. Look for zoomposition=[zoom level] in the ini.htm file.
*   Getzoompositon is mispelled in the Lumens vb.htm, and is missing an “i”.
## Home position
Returns camera to straight dead center

| <sub> **Function** </sub>|<sub> **Command** </sub>|<sub> **Variable** </sub>|<sub> **Values** </sub>|<sub> **Comments** </sub>|
| :--- | :--- | :--- | :--- | :--- |
|<sub>  Home Position</sub> |<sub> http://[camera ip]/vb.htm?[action]=1&_=[UTS] </sub>|<sub> [camera ip] </sub>|<sub> Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] </sub>|<sub> Current Unix time stamp</sub> |  |
|   |  | <sub>[action] </sub>|<sub> ptzgotohome </sub>|<sub> Moves camera to home position </sub>|

#### Notes:

* Do NOT follow ptzgotohome by a “pstop” command; it will stop the camera from moving all the way to the home position.
#### Example:
Move the camera at IP address 192.168.2.137 to the home position.  Remember to NOT follow a ptzgotohome by a ptstop command.
```
http://192.168.2.137/vb.htm?ptzgotohome=1&_=1574814134541
```

## Presets
Sets and recalls presets saved in the camera itself.  Presets include PTZ location plus camera settings such as exposure, whitebalance, etc.


 | <sub> **Function** </sub>| <sub>**Command** </sub>| <sub>**Variable** </sub>| <sub>**Values** </sub>| <sub>**Comments** </sub>|
| :--- | :--- | :--- | :--- | :--- |
| <sub> Preset </sub>| <sub>http://[camera ip]/vb.htm?[action]=[position number]&_=[UTS]</sub> | <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[action] </sub>| <sub>[loadpreset] </sub>| <sub>Position “call” </sub>|
|   |  |  | <sub>[savepreset] </sub>| <sub>Position “set” </sub>|
|   |  | <sub>[position number]</sub> | <sub>0 </sub>| <sub>Lowest preset number</sub> |
|   |  |  | <sub>... </sub>| <sub>Presets 0 through 127</sub> |
|   |  |  | <sub>127 </sub>| <sub>Highest preset number</sub>  | 

#### Notes:
* Do NOT follow load preset by a stop command; it will stop the camera from moving all the way to the preset location.
* Loading a preset may change every camera parameter including but not limited to  zoom, whitebalance, exposure, etc.  This allows the various presets stored in the camera  to account for different venues, lighting conditions of various camera angles, and other factors.  This does however mean that all camera parameters may have changed after loading a camera preset, and whatever parameters that were previously tracked in the user interface as local variables may no longer be relevant.  It is recommended to reload all camera settings into the UI from a call to [ini.htm](https://github.com/jdeananderson/Lumens-IP-Camera-Control/wiki/Protocol:--htm-files#ini.htm) after calling a camera preset.
