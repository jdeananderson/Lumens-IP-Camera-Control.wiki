Camera motion is controlled by passing actions to vb.htm.  Each action should receive a response of “OK” followed by the name of the action.  Multiple actions can be passed on one line, separated by an “&”.  For instance, it is possible to tell the camera on one line to go to a preset, and then start panning right.  

## Pan & tilt

Moves the camera up, down, left, and right


<table>
  <tr>
   <td><strong>Function</strong>
   </td>
   <td><strong>Command</strong>
   </td>
   <td><strong>Variable</strong>
   </td>
   <td><strong>Values</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>Pan & Tilt
   </td>
   <td>http://[camera ip]/vb.htm?[action]=1&_=[UTS]
   </td>
   <td>[camera ip]
   </td>
   <td>Camera’s current ip
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[UTS]
   </td>
   <td>Current Unix time stamp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[action]
   </td>
   <td>tiltupstart
   </td>
   <td>Starts moving camera ‘up’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>tiltdownstart
   </td>
   <td>Starts moving camera ‘down’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panleftstart
   </td>
   <td>Starts moving camera ‘left’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panrightstart
   </td>
   <td>Starts moving camera ‘right’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panlefttiltup
   </td>
   <td>Starts moving camera ‘left & up’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panrighttiltup
   </td>
   <td>Starts moving camera ‘right & up’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panlefttiltdown
   </td>
   <td>Starts moving camera ‘left & down’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>panrighttiltdown
   </td>
   <td>Starts moving camera ‘right & down’
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>ptstop
   </td>
   <td>Stops all camera motion
   </td>
  </tr>
</table>


Notes:



*   Returns:  “OK panrightstart” 
*   All pan and tilt commands will start the camera in motion in the specified direction until told to "ptstop".  
*   Send the move commands about 10 times a second or so.
*   There does not seem to be a way within the URL controls to change the pan or tilt speeds.

|  Pan & Tilt | http://[camera ip]/vb.htm?[action]=1&_=[UTS] | [camera ip] | Camera’s current ip |  |
| :--- | :--- | :--- | :--- | :--- |
|   |  | [UTS] | Current Unix time stamp |  |
|   |  | [action] | tiltupstart | Starts moving camera ‘up’ |
|   |  |  | tiltdownstart | Starts moving camera ‘down’ |
|   |  |  | panleftstart | Starts moving camera ‘left’ |
|   |  |  | panrightstart | Starts moving camera ‘right’ |
|   |  |  | panlefttiltup | Starts moving camera ‘left & up’ |
|   |  |  | panrighttiltup | Starts moving camera ‘right & up’ |
|   |  |  | panlefttiltdown | Starts moving camera ‘left & down’ |
|   |  |  | panrighttiltdown | Starts moving camera ‘right & down’ |
|   |  |  | ptstop | Stops all camera motion |

## Zoom
Changes the zoom level of the camera lens


<table>
  <tr>
   <td><strong>Function</strong>
   </td>
   <td><strong>Command</strong>
   </td>
   <td><strong>Variable</strong>
   </td>
   <td><strong>Values</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>Zoom
   </td>
   <td>http://[camera ip]/vb.htm?[action]=[zoomposition]&_=[UTS]
   </td>
   <td>[camera ip]
   </td>
   <td>Camera’s current ip
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[UTS]
   </td>
   <td>Current Unix time stamp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[action]
   </td>
   <td>zoompositionfromindex
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[zoomposition]
   </td>
   <td>1
   </td>
   <td>Lowest zoom position
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>...
   </td>
   <td>Ranges from 1 to 37
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>37
   </td>
   <td>Highest zoom position
   </td>
  </tr>
</table>


Notes:



*   [zoomposition] returns “OK zoompositionfromindex “
*   The 37 zoom levels correspond to the “levels” of zoom as seen below.  So for example, a zoomposition of “1” is a 1x  zoom, and a zoomposition of “8” is a “1.7x” zoom.

[1,1.1,1.2,1.3,1.4,1.5,1.6,1.7,1.8,1.9,2,2.2,2.4,2.6,2.8,3,3.3,3.6,4,4.5,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]



*   There does not seem to be a way within the URL controls to change the zoom speed.

## Query current zoom level
Returns current zoom level of the camera


<table>
  <tr>
   <td><strong>Function</strong>
   </td>
   <td><strong>Command</strong>
   </td>
   <td><strong>Variable</strong>
   </td>
   <td><strong>Values</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>Query zoom position
   </td>
   <td>http://[camera ip]/vb.htm?getzoompositon&_=[UTS]
   </td>
   <td>[camera ip]
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>[UTS]
   </td>
   <td>Current Unix time stamp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>Returns:  
<p>
OK getzoompositon=[zoom level] 
<p>
from the camera
   </td>
   <td>1
   </td>
   <td>Lowest “zoom level” queried
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>...
   </td>
   <td>[zoom level] returned from camera ranges from 1 to 37
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>37
   </td>
   <td>Highest “zoom level” queried
   </td>
  </tr>
</table>


Notes:



*   Many camera settings may have changed after loading a preset, and it is preferred to load  ini.htm call to retrieve all camera settings into the UI. Look for zoomposition=[zoom level] in the ini.htm file.
*   Getzoompositon is mispelled in the Lumens vb.htm, and is missing an “i”.
## Home Position
## Presets