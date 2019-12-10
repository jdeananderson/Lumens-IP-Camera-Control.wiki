## Picture settings
Picture settings are software based effects that can be applied to the picture.  Camera settings affect how the lens and sensor capture the image, picture settings use software to change the transmitted image from the camera.

### Picture effect
Force picture to black and white or invert colors.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Picture Effect </sub> | <sub>http://[camera ip]/vb.htm?pictureeffectnameindex=[effect]&_=[UTS] </sub>|<sub> [camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] </sub>|<sub> Current Unix time stamp</sub> |  |
|   |  |<sub> [effect] </sub>|<sub> 0</sub> |<sub> Off (no effect applied)</sub> |
|   |  |  |<sub> 1 </sub>| <sub>Neg (colors reversed) </sub>|
|   |  |  |<sub> 2 </sub>| <sub>B&W (black and white) </sub>|
#### Notes:
* Ini.htm:  pictureeffectname=Off;Neg;B&W

### 2D Dynamic noise reduction
Used to reduce digital artifacts or “snow” created by high digital gain in low light pictures.  Typically used to clean up the foreground in poorly lit security camera images, such as an area under a streetlight.  Using 2D NR the area under the streetlight would be clear, but the entire poorly lit background would be grainy with digital artifacts.  High 2D NR values do not handle moving objects well.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
|<sub>  2D NR </sub>| <sub>http://[camera ip]/vb.htm?img2dnrnameindex=[value]&_=[UTS] </sub>|<sub> [camera ip]</sub> | <sub>Camera’s current ip </sub>|  |
|   |  |<sub> [UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[value] </sub>|<sub> 0 </sub>|<sub> Off (no effect applied) </sub>|
|   |  |  |<sub> ... </sub>| <sub>Value ranges from 0 to 5</sub> |
|   |  |  | <sub>5 </sub>| <sub>Maximum effect applied </sub>|
#### Notes:
* Ini.htm:  img2dnrname=Auto;Off;1;2;3;4;5

### 3D Dynamic noise reduction
Similar to 2D NR, but designed to handle moving objects better.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> 3D NR </sub>|<sub>http://[camera ip]/vb.htm?img3dnrnameindex=[value]&_=[UTS]</sub> | <sub>[camera ip] </sub>| <sub>Camera’s current ip</sub> |  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[value] </sub>| <sub>0 </sub>| <sub>Off (no effect applied)</sub> |
|   |  |  | <sub>1 </sub>| <sub>Low </sub>|
|   |  |  | <sub>2 </sub>| <sub>Typ </sub>|
|   |  |  | <sub>3</sub> | <sub>Max </sub>|
|   |  |  | <sub>4 </sub>| <sub>Auto </sub>|
#### Notes:
* Ini.htm:  img3dnrname=Off;Low;Typ;Max;Auto

### Image modes
Image modes adjust the brightness, contrast, saturation, black level, gamma, and skin tone of the image.  There are 6 preset modes and a “custom” mode where the user can manually specify the brightness and contrast of the image   The user can alter the sharpness of the image in all modes.  

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Image Mode </sub>| <sub>http://[camera ip]/vb.htm?imagemodenameindex=[mode]&_=[UTS] </sub>| <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[mode] </sub>| <sub>0 </sub>| <sub>Mode 1: Brightness 13, Conrast 16, Saturation 9, BL Type2, Gamma 1, ST 1 </sub>|
|   |  |  | <sub>1 </sub>| <sub>Mode 2: Brightness 13, Contrast 13, Saturation 12, BL Off, Gamma 1, ST 1 </sub>|
|   |  |  | <sub>2 </sub>| <sub>Mode 3: Brightness 13, Contrast 11, Saturation 5, BL Off, Gamma 0, ST 1 </sub>|
|   |  |  | <sub>3 </sub>| <sub>Mode 4: Brightness 13, Contrast 13, Saturation 13, BL OFF, Gamma 1, ST 1 </sub>|
|   |  |  | <sub>4 </sub>| <sub>Mode 5: Brightness 13, Contrast 19, Saturation 10, BL Type1, Gamma 2, ST 2 </sub>|
|   |  |  |<sub> 5 </sub>| <sub>Mode 6: Brightness 13, Contrast 16, Saturation 7, BL 1, Gamma 0, ST 2 </sub>|
|   |  |  | <sub>6 </sub>| <sub>Custom: User sets Brightness, Contrast, Saturation, Black Level, Gamma, Skin Tone, and Saturation </sub>|
#### Notes:
* Ini.htm:  imagemodename=Mode1;Mode2;Mode3;Mode4;Mode5;Mode6;Custom
* Call ini.htm after changing modes to get values of brightness, contrast and saturation from the camera and display in the UI


### Black level
Black Level adjusts how black dark areas of an image appear. 

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Black Level </sub>| <sub>http://[camera ip]/vb.htm?blacklevelnameindex=[level]&_=[UTS]</sub> | <sub>[camera ip]</sub> | <sub>Camera’s current ip</sub> |  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[level] </sub>| <sub>0 </sub>| <sub>Off (Brightest setting)</sub> |
|   |  |  |<sub> 1 </sub>| <sub>Type1: </sub>|
|   |  |  | <sub>2 </sub>| <sub>Type2: </sub>|
|   |  |  | <sub>3 </sub>| <sub>Type3: </sub>|
|   |  |  | <sub>4 </sub>| <sub>Type4: </sub>|
|   |  |  | <sub>5 </sub>| <sub>Type5: (Darkest setting) </sub>|
#### Notes:
* Ini.htm:  blacklevelname=Off;Type1;Type2;Type3;Type4;Type5
* Only available to be set by the user in Custom mode

### Gamma correction
A form of contrast adjustment.

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Gamma Correction </sub>| <sub>http://[camera ip]/vb.htm?gammanameindex=[correction]&_=[UTS] </sub>| <sub>[camera ip] </sub>| <sub>Camera’s current ip</sub> |  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[correction]</sub> |<sub> 0 </sub>|<sub> 0 </sub>|
|   |  |  | <sub>...</sub> | <sub>Correction ranges from 0 to 3 </sub>|
|   |  |  | <sub>3</sub> |<sub> 3 </sub>|
#### Notes:
* Ini.htm:  gammaname=0;1;2;3

### Skin tone

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
|  <sub>Skin Tone</sub> | <sub>http://[camera ip]/vb.htm?skintonenameindex=[tone]&_=[UTS]</sub> | <sub>[camera ip]</sub> | <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS]</sub> | <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[tone]</sub> | <sub>0 | <sub>0 is the lowest value</sub> |
|   |  |  | <sub>... </sub>| <sub>Tone ranges from 0 to 5</sub> |
|   |  |  | <sub>5 </sub>| <sub>5 is the highest value</sub> |
#### Notes:
* Ini.htm:  skintonename=0;1;2;3;4;5

### Brightness
Affects how bright or dark the image appears

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Brightness </sub>| <sub>http://[camera ip]/vb.htm?brightness=[level]&_=[UTS] </sub>| <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[level] </sub>|<sub> 0 </sub>| <sub>0 is the lowest and darkest value </sub>|
|   |  |  | <sub>... </sub>| <sub>Level ranges from 0 to 25 </sub>|
|   |  |  | <sub>25 </sub>| <sub>25 is the highest and brightest value</sub> |

### Contrast
Contrast is the difference in luminance or color that makes an object (or its representation in an image or display) distinguishable. In visual perception of the real world, contrast is determined by the difference in the color and brightness of the object and other objects within the same field of view.  (Wikipedia)

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Contrast </sub>| <sub>http://[camera ip]/vb.htm?contrast=[level]&_=[UTS] </sub>| <sub>[camera ip]</sub> | <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp </sub>|  |
|   |  | <sub>[level] </sub>| <sub>0 </sub>| <sub>0 is the lowest value </sub>|
|   |  |  | <sub>... </sub>| <sub>Level ranges from 0 to 25 </sub>|
|   |  |  | <sub>25</sub>| <sub>25 is the highest value </sub>|

### Saturation
Adjusts how much color appears in the image. 

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
|  <sub>Saturation</sub> | <sub>http://[camera ip]/vb.htm?saturation=[level]&_=[UTS]</sub> | <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[level] </sub>| <sub>0</sub> | <sub>0 is the lowest value and will make the image appear black and white</sub> |
|   |  |  | <sub>... </sub>| <sub>Level ranges from 0 to 25 </sub>|
|   |  |  | <sub>5 </sub>| <sub>25 is the highest value </sub>|

### Sharpness
Affects the detail, clarity, and contrast of the image

|  **Function** | **Command** | **Variable** | **Values** | **Comments** |
| :--- | :--- | :--- | :--- | :--- |
| <sub> Sharpness </sub>| <sub>http://[camera ip]/vb.htm?sharpness=[level]&_=[UTS]</sub> | <sub>[camera ip] </sub>| <sub>Camera’s current ip </sub>|  |
|   |  | <sub>[UTS] </sub>| <sub>Current Unix time stamp</sub> |  |
|   |  | <sub>[level] </sub>| <sub>0 </sub>| <sub>0 is the lowest value </sub>|
|   |  |  | <sub>... </sub>| <sub>Level ranges from 0 to 15</sub> |
|   |  |  | <sub>5 </sub>| <sub>15 is the highest and “sharpest” value </sub>|