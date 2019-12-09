## What is Lumens IP Camera Control?
Lumens IP Camera Control is an open source software project designed to control multiple Lumens IP cameras in a live event broadcast-type setting.  The camera operator can view live, low-latency video from the cameras and control both the pan tilt and zoom (PTZ) of the camera, as well as exposure, focus and other vital settings of the cameras from a single interface.  PTZ camera control functions can be controlled with a mouse, keyboard, or a USB game controller.  Camera preferences for different cameras and venues can be saved on a computer and recalled for later use.  

## How is this project different than the control software from Lumens?
The biggest difference between this project and the Lumens software (both their on-camera firmware website, and their app) is that the Lumens software appears to be optimized for security cameras whereas this project is optimized to be used in a live-event broadcast environment. It adds keyboard shortcuts, game controller camera steering, and the ability to do all of this with multiple cameras easily and quickly.  

## How does Lumens IP Camera Control talk to the cameras?
This project uses [Lumens HTTP Protocol](Lumens-HTTP-Protocol) instead of the Lumens C++ SDK API, ONVIF, or Visca over IP.  This project was implemented using the Lumens HTTP protocol to create a portable application in a high-level language that was relatively quick to code, and works on virtually any web browser on any computer.  It does not support serial control.
