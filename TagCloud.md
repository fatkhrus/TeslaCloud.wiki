#TagCloud description
If you want to setup card for WEB interface of TeslaCloud you can do it by setting up Tag([Cloud tab](https://teslascada.com/HTML/cloud3.html)) in TeslaSCADA IDE. But if you don't want to use TeslaSCADA2 Runtime during working with your device you can setup it inside your sketch. (TagCloud works only with ESP devices).

## Content
- [Initialization](#init)
- [Example](#example)

<a id="init"></a>
## Initialization
TagCloud is a structure:
```cpp
struct TagCloud{
  bool usevalue; // use or not Tag Cloud card
  String unit=""; //unit of the represented value
  String description=""; //description of the represented value
  View viewtype=VIEW_VALUE; //type of the card. Possible values: VIEW_VALUE, VIEW_CIRPROGRESS, VIEW_PROGRESS, 
//VIEW_ICON, VIEW_BUTTON, VIEW_INPUT, VIEW_SLIDE, VIEW_KNOB
  String icon=""; //icon of the card. Name of the iconst you can find [here](https://fonts.google.com/icons?icon.set=Material+Icons)
  float minvalue=0; //minimum value
  float maxvalue=0; //maximum value

  ColorRange color1; //foreground (text, lines, etc) color for the range (description of the ColorRange structure below)
  ColorRange color2; //foreground (text, lines, etc) color for the range (description of the ColorRange structure below)
  ColorRange bgcolor1;//background color for the range (description of the ColorRange structure below)
  ColorRange bgcolor2;//background color for the range (description of the ColorRange structure below)

};
struct ColorRange{
    float from; // from what value the color is implemented
    float to; // to what value the color is implemented
    uint32_t color=0xFFFFFFFF; // implemented color (default color below)
};
#define BLACK 0x000000
#define WHITE 0xFFFFFF
#define BLUE 0x0000FF
#define RED 0xFF0000
#define GREEN 0x00FF00
#define YELLOW 0xFFFF00
#define CYAN 0x00FFFF
#define MAGENTA 0xFF00FF
```
 
<a id="examplearduino"></a>
## Example for Arduino
```cpp
// example read pins from the Arduino UNO and send it to the Tesla Cloud
// get other tag's value and write it to Arduino other pin.

#include "TeslaCloud.h"

IPAddress ip(192,168,1,55); //setup static IP address
TeslaCloud cloudclient("username","password",1); //create cloud client with username, password and deviceid

void setup(){
  Serial.begin(9600);
 
  //cloudclient.connect(); //connect by getting IP address for DHCP. This command takes more sketch memory than connecting by using static IP address
  cloudclient.connect(ip); //connect by using static IP address
  
  Tag tag("BUT", 7, INPUT_PULLUP); //setup tag with name "BUT" for reading value from 7 pin 
  cloudclient.addTag(tag); // bind tag to the cloud. In the loop every timer period (default 1000ms) pin be readed and send to the cloud if the value is changed
  
   Tag tag2("L3", 3, OUTPUT, DIGITAL_PIN); //setup tag with name "L3" for writing value to 3 pin
  cloudclient.addTag(tag2); // bind tag the cloud
}

void loop(){    
  if (cloudclient.run()); //every cycle request pins and if the value is changed send to the Tesla Cloud. Also if new value comes from the Cloud it will be written into the output tag.
}
```