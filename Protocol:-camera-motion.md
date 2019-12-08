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
### Zoom
### Query current zoom level
### Home Position
### Presets