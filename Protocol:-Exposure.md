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