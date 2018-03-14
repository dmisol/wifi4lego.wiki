Hi

Activities were held in late 2016 / early 2017 with the intention to amuse and involve my younger child. PCB layout makes Mike proud )

### Video!
As an example, used to animate 60122 Lego kit. [It works](https://drive.google.com/open?id=0B4U9DwsV1R8dekFYT3lqWlJ2TWM)

### Schematics is done in Eagle, it is really trivial:
* ESP 8266 module, "ESP-03"
* DC/DC module, so-called "mini-360" from a well-known store (either tune it for 3.3V output and fix it, or replace variable resistor with 2.2k one)
* switch and 3 PWM outputs to servo's

[They call it BOM](https://drive.google.com/open?id=1tYXijh2lEjUKmILAgsS0BD3oJTRqAwST)

### Mechanical, OpenSCAD
Conventional 9g servos were modified to enable 360 degree rotation and imprinted into 3d model.

Enormous amount of time was spent to tune various 3d models with my imperfect printer, some of them are git-ed, other lost.

Operates with 4 AAA rechargeable batteries. 

### Finally, the software!
Sources of inspiration:
* [A perfect http server by Jeroen](https://github.com/Spritetm)
* Unfortunately I can't mention the author of javascript example..

Briefly, it's about embedded ESP8266 (WiFi AP with Web server) + html and javascript + websocket.

No need to setup any Android/IOS app

_All sources is shared "as is", sorry for this_
  


