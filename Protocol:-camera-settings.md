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
### White balance
### Mirror
### Exposure