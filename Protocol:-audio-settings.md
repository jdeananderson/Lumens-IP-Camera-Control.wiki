## Audio Settings
Any change in audio settings always invokes 4 web calls;  the first sets if the audio is enabled or disabled, the second adjusts or reaffirms all audio parameters, the fourth runs the reloadflag code, and finally a call to ini.htm is made to query the current settings that the camera now has stored.  See example below:
```
http://192.168.2.136/vb.htm?audioenable=0&_=1575729620818
http://192.168.2.136/vb.htm?encoding=1&samplerate=0&audiomode=0&audioinvolume=9&audiodelayenable=0&audiodelay=1&_=1575729620968
http://192.168.2.136/vb.htm?paratest=reloadflag&_=1575729621067
http://192.168.2.136/ini.htm
```

Audio Enable
http://192.168.2.136/vb.htm?audioenable=0&_=1575729620818
0 is of, 1 is on

Volume 0-10
Preview?:
http://192.168.2.136/vb.htm?volumenessId=9&_=1575731754833
Actual after “okay” is pushed:
audioinvolume=9

Delay 0-500
Preview?
http://192.168.2.136/vb.htm?delaynessId=152&_=1575732019927
Actual after “ok” is pushed:
audiodelay=1

Encoding
0 = G.711
1 = AAC

G7.11, 8khz
http://192.168.2.136/vb.htm?encoding=0&samplerate=0&audiomode=1&audioinvolume=10&audiodelayenable=1&audiodelay=500&_=1575732443749
G.711, 16khz
http://192.168.2.136/vb.htm?encoding=0&samplerate=1&audiomode=1&audioinvolume=10&audiodelayenable=1&audiodelay=500&_=1575732358428

AAC 44.1khz
http://192.168.2.136/vb.htm?encoding=1&samplerate=0&audiomode=1&audioinvolume=10&audiodelayenable=1&audiodelay=500&_=1575732808999
AAC 48khz
http://192.168.2.136/vb.htm?encoding=1&samplerate=1&audiomode=1&audioinvolume=10&audiodelayenable=1&audiodelay=500&_=1575732849772
