## Exposure
Camera exposure controls how light reaches the camera sensor.  There are 5 exposure modes, that use various parameters.

### Exposure modes
Exposure is controlled by one of 5 modes as seen in the table below.  Each mode is controlled by parameters as seen in two tables below.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Exposure mode</sub> |<sub> http://[camera ip]/vb.htm?exposuremodeindex=[mode]&_=[UTS]</sub> |<sub> [camera ip]</sub> |<sub> Camera’s current ip</sub> |  |
|   |  | <sub>[UTS]</sub> | <sub>Current Unix time stamp</sub> |  |
|   |  |<sub> [mode]</sub> | 0</sub> | <sub>Full Auto </sub>|
|   |  |  |<sub> 1</sub> |<sub> Shutter Priority</sub> |
|   |  |  |<sub> 2 </sub>|<sub> Iris Priority </sub>|
|   |  |  |<sub> 3</sub> | <sub>Manual</sub> |
|   |  |  |<sub> 4</sub> | <sub>White Board</sub>|
|   |  |  |<sub> 5</sub> | <sub>Smooth Auto </sub>|

#### Notes:
* Ini.htm: exposuremodename=Full Auto;Shutter Pri;Iris Pri;Manual;White Board;Smooth Auto

### Parameters used by each of the 5 exposure modes

|  **Exposure mode** | **Parameters used** | **Mode Description** |
| :--- | :--- | :--- |
|  <sub>Full Auto</sub> | <sub>Exposure compensation and Wide dynamic range</sub> | <sub>Automatic exposure, but user can customize image using exposure compensation and WDR. </sub>|
|  <sub>Shutter Priority </sub>| <sub>Exposure compensation, Wide dynamic range and Shutter speed</sub> | <sub>User sets a shutter speed and remaining parameters are chosen for optimal exposure. User can customize image using exposure compensation and WDR. </sub>|
|  <sub>Iris Priority</sub> | <sub>Exposure compensation, Iris Priority, and Wide dynamic range</sub> | <sub>User sets iris opening and remaining parameters are chosen for optimal exposure User can customize image using exposure compensation and WDR. </sub>|
| <sub> Manual</sub> | <sub>Gain, Iris, Wide dynamic range and Shutter Speed </sub>| <sub>User has complete manual control of exposure. </sub>|
| <sub> White Board</sub>|<sub> None</sub> |<sub> Settings optimized for an instructor in front of a white board.</sub> |
| <sub> Smooth Auto |<sub> None |<sub> </sub> |

### Exposure compensation
Allows user control to brighten and darken an image while using one of the various automatic exposure control modes.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Exposure Compensation</sub> | http://[camera ip]/vb.htm?exposurelevelname=[level]&_=[UTS]</sub> |<sub> [camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  |<sub> [level] </sub>| <sub>-6</sub> |<sub> Lowest compensation level (darkest) </sub>|
|   |  |  | <sub>..</sub> | <sub>Levels range from -6 to 5</sub> |
|   |  |  | <sub>5</sub> | <sub>Highest compensation level (brightest) </sub>|

### Wide dynamic range (WDR)
Combines multiple frames of video to try and compensate for areas of overexposure and areas of underexposure in the picture.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub>  Wide dynamic range (WDR) </sub> | <sub> http://[camera ip]/vb.htm?wdridx=[setting]&_=[UTS]</sub> | <sub> [camera ip] </sub>|  <sub>Camera’s current ip</sub> |  |
|   |  |  <sub>[UTS] </sub>|  <sub>Current Unix time stamp </sub>|  |
|   |  |  <sub>[setting] </sub>| <sub> 0 </sub>| <sub> WDR off </sub>|
|   |  |  | <sub> ... </sub>| <sub> Values range from 0 through 5 </sub>|
|   |  |  | <sub> 5 </sub>| <sub> Maximum compensation for high contrast lighting conditions.</sub> |

### Shutter Priority Speed 
Manually set shutter speed, all other exposure settings are automatic.  User can also set exposure compensation and WDR

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Shutter Priority Speed</sub> | <sub>http://[camera ip]/vb.htm?shutterpriidx=[speed]&_=[UTS] </sub>| <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[speed] </sub>| <sub>0</sub> | <sub>Fastest shutter speed of 1/10000 </sub>|
|   |  |  | <sub>...</sub> | <sub>Shutter speeds range from 0 to 21. Numbers 0-21 map to speeds returned by shutterpriname in ini.htm. (See note below)</sub> |
|   |  |  | <sub>21 </sub>| <sub>Slowest shutter speed of 1/1 </sub>|
#### Notes:
* Ini.htm:  shutterpriname=1/10000;1/5000;1/3000;1/2500;1/2000;1/1500;1/1000;1/725;1/500;1/350;1/250;1/180;1/120;1/100;1/90;1/60;1/30;1/15;1/8;1/4;1/2;1/1
