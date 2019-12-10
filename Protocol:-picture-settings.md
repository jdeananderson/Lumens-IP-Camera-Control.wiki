## Picture settings
Picture settings are software based effects that can be applied to the picture.  Camera settings affect how the lens and sensor capture the image, picture settings use software to change the transmitted image from the camera.

### Picture effect
Force picture to black and white or invert colors.
#### Notes:
* Ini.htm:  pictureeffectname=Off;Neg;B&W

### 2D Dynamic noise reduction
Used to reduce digital artifacts or “snow” created by high digital gain in low light pictures.  Typically used to clean up the foreground in poorly lit security camera images, such as an area under a streetlight.  Using 2D NR the area under the streetlight would be clear, but the entire poorly lit background would be grainy with digital artifacts.  High 2D NR values do not handle moving objects well.

#### Notes:
* Ini.htm:  img2dnrname=Auto;Off;1;2;3;4;5

### 3D Dynamic noise reduction
Similar to 2D NR, but designed to handle moving objects better.


#### Notes:
* Ini.htm:  img3dnrname=Off;Low;Typ;Max;Auto

### Image modes
Image modes adjust the brightness, contrast, saturation, black level, gamma, and skin tone of the image.  There are 6 preset modes and a “custom” mode where the user can manually specify the brightness and contrast of the image   The user can alter the sharpness of the image in all modes.  

#### Notes:
* Ini.htm:  imagemodename=Mode1;Mode2;Mode3;Mode4;Mode5;Mode6;Custom
* Call ini.htm after changing modes to get values of brightness, contrast and saturation from the camera and display in the UI


### Black level
Black Level adjusts how black dark areas of an image appear. 

#### Notes:
* Ini.htm:  blacklevelname=Off;Type1;Type2;Type3;Type4;Type5
* Only available to be set by the user in Custom mode

### Gamma correction
A form of contrast adjustment.

#### Notes:
* Ini.htm:  gammaname=0;1;2;3

### Skin tone


#### Notes:
* Ini.htm:  skintonename=0;1;2;3;4;5

### Brightness
Affects how bright or dark the image appears
### Contrast
Contrast is the difference in luminance or color that makes an object (or its representation in an image or display) distinguishable. In visual perception of the real world, contrast is determined by the difference in the color and brightness of the object and other objects within the same field of view.  (Wikipedia)

### Saturation
Adjusts how much color appears in the image. 
### Sharpness
Affects the detail, clarity, and contrast of the image