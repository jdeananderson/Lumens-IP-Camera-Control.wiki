## Camera settings
Camera settings are changed by passing parameters and values to vb.htm.  Each parameter update should receive an “OK” response, followed by the parameter name.  Multiple parameters can be altered on one command line by an “&” separator.  If multiple parameters are submitted, multiple responses are returned each with their own “OK” status (or other status) followed by the parameter name.  

All parameter updates are followed shortly thereafter by a paratest=reloadflag command:  http://[camera ip]/vb.htm?paratest=reloadflag&_=[UTS]

### Focus
### White balance
### Mirror
### Exposure