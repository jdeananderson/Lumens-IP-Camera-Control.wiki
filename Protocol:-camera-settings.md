## Camera settings
Camera settings are changed by passing parameters and values to vb.htm.  Each parameter update should receive an “OK” response, followed by the parameter name.  Multiple parameters can be altered on one command line by an “&” separator.  If multiple parameters are submitted, multiple responses are returned each with their own “OK” status (or other status) followed by the parameter name.  

All parameter updates are followed shortly thereafter by a paratest=reloadflag command:  
```
http://[camera ip]/vb.htm?paratest=reloadflag&_=[UTS]
```

### Focus
Controls focusing of the camera lens.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Manual Focus </sub>| <sub>http://[camera ip]/vb.htm?focusautoidx=0&afzoomtrackingidx=[ptz assist]&_=[UTS]</sub> |<sub> [camera ip] </sub>| <sub>Camera’s current ip</sub> |  |
|   |  | <sub>[UTS] </sub>|<sub> Current Unix time stamp </sub>|  |
|   |  |<sub> [ptz assist] </sub>|<sub> 0 </sub>|<sub> PTZ assist disabled </sub>|
|   |  |  |<sub> 1 </sub>| <sub>PTZ assist enabled </sub>|
|<sub>  Manual Focus Position</sub> | <sub>http://[camera ip]/vb.htm?focuspositon=[position number]&_=[UTS] (see notes 2 and 3) </sub>|<sub> [camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[position number] </sub>| <sub>0 </sub>|<sub> 0 is the furthest focus position </sub>|
|   |  |  |<sub> ... </sub>| <sub>0 through 963 </sub>|
|   |  |  | <sub>963 </sub>| <sub>963 is the closest focus position </sub>|
|  <sub>Auto Focus </sub>| <sub>http://[camera ip]/vb.htm?focusautoidx=1&afsensitivityidx=[af sensitivity]&afspeednameidx=[af speed] &afframenameidx=[af frame]&_=[UTS] </sub>|<sub> [camera ip] </sub>|<sub> Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>|<sub> Current Unix time stamp </sub>|  |
|   |  | <sub>[af sensitivity] </sub>|<sub> 0</sub> | <sub>Auto focus sensitivity “low” </sub>|
|   |  |  | <sub>1 </sub>| <sub>Auto focus sensitivity “Middle” </sub>|
|   |  |  | <sub>2 </sub>| <sub>Auto focus sensitivity “high” </sub>|
|   |  | <sub>[af speed] </sub>|<sub> 0 </sub>|<sub> AF speed “Fast”</sub> |
|   |  |  |<sub> 1 </sub>| <sub>AF speed “Normal” </sub>|
|   |  | <sub>[af frame] </sub>|<sub> 0 </sub>| <sub>AF based on “Full Frame” </sub>|
|   |  |  | <sub>1 </sub>| <sub>AF uses only “Center” </sub>|
|  <sub>Zoom Tracking | <sub>http://[camera ip]vb.htm?afzoomtrackingidx=[tracking state]&=[UTS] </sub>| <sub>[camera ip] </sub>| <sub>Camera’s current ip</sub> |  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[tracking state]</sub> |<sub> 1 </sub>| <sub>Zoom tracking “on”</sub> |
|   |  |  | <sub>0 </sub>| <sub>Zoom tracking “off” </sub>|

#### Notes:
* “Focus lock” can be obtained by changing the camera into manual focus mode with ptz assist disabled.  Focus lock allows a camera operator to ensure that the autofocus mechanism won’t “hunt” around for exact focus during a live production.  
* Focuspositon IS misspelled in the Lumens command set, and is missing an “i”
* To set manual focus to a particular position, it is necessary to put the camera in manual focus mode with ptz assist disabled prior to sending the focuspositon command.  
* Not all focus position numbers are available at all zoom levels.  The camera can get very confused if focus is set to a number and the zoom level is changed to a number where the focus level is not valid.  Even if presets are called, and zoom levels are changed, the camera may not recover.  You must reboot the camera for it to recover.  It is recommended to use autofocus, turn off autofocus to “lock” the zoom, and then change the zoom number in small increments to lock camera  focus into position. 
* All parameter updates are followed shortly thereafter by a paratest=reloadflag command: 
```
http://[camera ip]/vb.htm?paratest=reloadflag&_=[UTS]
```
* Focus menu option names from ini.htm<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;focusautoname=Manual;Auto<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;afsensitivityname=Low;Middle;High<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;afspeedname=Fast;Normal<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;afframename=Full Frame;Center<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;afzoomtrackingname=On;Off<br/>


### White balance
### Mirror
### Exposure