## What is Lumens IP Camera Control?
Lumens IP Camera Control is an open source software project designed to control multiple Lumens IP cameras in a live event broadcast-type setting.  The camera operator can view live, low-latency video from the cameras and control both the pan tilt and zoom (PTZ) of the camera, as well as exposure, focus and other vital settings of the cameras from a single interface.  PTZ camera control functions can be controlled with a mouse, keyboard, or a USB game controller.  Camera preferences for different cameras and venues can be saved on a computer and recalled for later use.  

## How is this project different than the software from Lumens?
The biggest difference between this project and the Lumens software (both the on-camera website, and the app) is that this project is optimized to be used in a live-event broadcast environment.  It adds keyboard shortcuts, game controller camera steering, and the ability to do all of this with multiple cameras easily and quickly.  

## Advantages of IP Control vs Serial
IP camera control allows use of existing Ethernet networks in a building to control the cameras, and allows operators to get live, low-latency video of each camera on the operator's computer.  Each camera has a separate, dedicated Ethernet cable, instead of all cameras daisy-chained in serial (like Christmas lights).  This means that if one camera control wire is damaged or unplugged during a broadcast, control of only the one camera is lost instead of all cameras.  The IP commands are low-latency, and almost every parameter is available to change at any time.

## Lumens HTTP Control
This project uses [Lumens HTTP Control](Lumens-HTTP-Control) instead of the Lumens C++ SDK API, ONVIF, or Visca over IP.  This project was implemented using Lumens HTTP controls to create a highly portable application in a high-level language that was relatively quick to code, and works on virtually any web browser on any computer.
