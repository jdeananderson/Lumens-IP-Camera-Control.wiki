## What is Lumens IP Camera Control?
Lumens IP Camera Control is an open source software project designed to control multiple Lumens IP cameras in a live event broadcast-type setting.  The camera operator can view live, low-latency video from the cameras and control both the pan tilt and zoom (PTZ) of the camera, as well as exposure, focus and other vital settings of the cameras from a single interface.  PTZ camera control functions can be controlled with a mouse, keyboard, or a USB game controller.  Camera preferences for different cameras and venues can be saved on a computer and recalled for later use.  

## Advantages of IP Control vs Serial
IP camera control allows use of existing Ethernet networks in a building to control the cameras, and allows operators to get a live low-latency video view of each camera on the operator's computer.  Each camera has a separate, dedicated control wire, instead of all cameras daisy-chained in serial (like Christmas lights).  This means that if one camera control wire is damaged or unplugged during a broadcast, control of only the one camera is lost instead of all cameras.

## Lumens HTTP Control vs the Lumens C++ SDK API
Lumens does provide a C++ SDK API that allows full control of all functions of their IP Lumens cameras.  There is some  documentation and examples provided.  This open source project does NOT use this Lumens C++ SDK API.  Instead, this project uses HTTP calls to each camera's on-board webserver; the same web calls that are used when logging into the internal camera website to change settings, or use "Live View", etc.

This project was implemented using Lumens HTTP Controls rather than the C++ SDK API so a higher level programming language could be used to rapidly build the program instead of writing the entire application in C++.  If desired in the future, it would be possible to build a command-line camera control application using the C++ SDK API and have the UI of this project call the command line software to fill in the gaps if any commands are missing, or finer control was needed for some reason.

## What is Lumens HTTP Control, and where is the documentation?
Control of Lumens IP cameras through HTTP is made by sending GET requests with the appropriate parameters to various htm files contained in the camera firmware.  This is similar to the relatively standard HTTP CGI commands available on several popular PTZ cameras today, with a few exceptions:

1. Lumens cameras have their own completely different set of HTTP commands.
The **web calls are different** from standard CGI control, but similar.  You just need to know the syntax, which this Wiki attempts to provide.
2. There is currently **no way to change the PTZ speed**, but there are work-arounds for this.
3. **Lumens does not provide documentation** on use of their HTTP interface, but
his Wiki attempts to provide that documentation.  The documentation here on the Lumens HTTP protocol is based on a Lumens VC-A50P running firmware VIL123.

## What is meant by there is no way to change the HTTP PTZ speed?

The Lumens HTTP interface allows a user to pan, tilt, and zoom the camera, but it is not possible to change the speed of the pan, tilt, or zoom movements. The permanently set speeds used for HTTP control is slow, but reasonable for making fine adjustments during a broadcast, or creating presets.  The speed of recalling presets through HTTP control is set at maximum.  This means that once presets are established, a user can conveniently recall camera presets at maximum speed, and can then make fine PTZ adjustments at the slowest speed using the mouse, keyboard, or game controller.  This seems to be a reasonable workflow for live broadcast environments and is not a reason to be concerned about not having control of PTZ speeds. This also means that proportional speed control is not available when using a game controller like on many professional hardware controllers.  That means the controller reacts the same to pushing the joystick a little bit to the left verses all the way to the left...  in both of these cases, it will simply move the camera left at a slow speed.

## Lumens HTTP Control Documentation
Lumens does not provide documentation of their HTTP commands, however it is possible to monitor HTTP requests to the camera from a browser to fully document each web call made by the internal camera website.  The documentation here is based on the Lumens HTTP protocol from a Lumens VC-A50P camera running firmware VIL123.