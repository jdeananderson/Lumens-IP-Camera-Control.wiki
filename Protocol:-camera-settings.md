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
|   |  | [UTS] | Current Unix time stamp |  |
|   |  | [ptz assist] | 0 | PTZ assist disabled |
|   |  |  | 1 | PTZ assist enabled |
|  Manual Focus Position | http://[camera ip]/vb.htm?focuspositon=[position number]&_=[UTS] (see notes 2 and 3) | [camera ip] | Camera’s current ip |  |
|   |  | [UTS] | Current Unix time stamp |  |
|   |  | [position number] | 0 | 0 is the furthest focus position |
|   |  |  | ... | 0 through 963 |
|   |  |  | 963 | 963 is the closest focus position |
|  Auto Focus | http://[camera ip]/vb.htm?focusautoidx=1&afsensitivityidx=[af sensitivity]&afspeednameidx=[af speed] &afframenameidx=[af frame]&_=[UTS] | [camera ip] | Camera’s current ip |  |
|   |  | [UTS] | Current Unix time stamp |  |
|   |  | [af sensitivity] | 0 | Auto focus sensitivity “low” |
|   |  |  | 1 | Auto focus sensitivity “Middle” |
|   |  |  | 2 | Auto focus sensitivity “high” |
|   |  | [af speed] | 0 | AF speed “Fast” |
|   |  |  | 1 | AF speed “Normal” |
|   |  | [af frame] | 0 | AF based on “Full Frame” |
|   |  |  | 1 | AF uses only “Center” |
|  Zoom Tracking | http://[camera ip]vb.htm?afzoomtrackingidx=[tracking state]&=[UTS] | [camera ip] | Camera’s current ip |  |
|   |  | [UTS] | Current Unix time stamp |  |
|   |  | [tracking state] | 1 | Zoom tracking “on” |
|   |  |  | 0 | Zoom tracking “off” |
### White balance
### Mirror
### Exposure