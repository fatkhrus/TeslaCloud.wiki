#TagCloud description
If you want to setup card for WEB interface of TeslaCloud you can do it by setting up Tag([Cloud tab](https://teslascada.com/HTML/cloud3.html)) in TeslaSCADA IDE. But if you don't want to use TeslaSCADA2 Runtime during working with your device you can setup it inside your sketch. (TagCloud works only with ESP devices).

## Content
- [Initialization](#init)
- [Example](#example)
- [Result](#result)

<a id="init"></a>
## Initialization
TagCloud is a structure:
```cpp
struct TagCloud{
  bool usevalue; // use or not Tag Cloud card
  String unit=""; //unit of the represented value
  String description=""; //description of the represented value
  View viewtype=VIEW_VALUE; //type of the card. Possible values: VIEW_VALUE, VIEW_CIRPROGRESS, VIEW_PROGRESS, 
//VIEW_ICON, VIEW_BUTTON, VIEW_INPUT, VIEW_SLIDER, VIEW_KNOB
  String icon=""; //icon of the card. Name of the iconst you can find here: https://fonts.google.com/icons?icon.set=Material+Icons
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
 
<a id="example"></a>
## Example
```cpp
#include "TeslaCloud.h"

const char* ssid="ssid"; //your router's ssid
const char* password = "pass"; //your router's password
TeslaCloud cloudclient("username","password",1); //create cloud client with username, password of Tesla Cloud account and deviceid

void setup(){
  Serial.begin(115200);
 

  cloudclient.connect(ssid, password); //connect to Wi-Fi by using ssid and password
  Tag tag("ANALOG", 0, INPUT, ANALOG_PIN); //setup tag with name "ANALOG" for reading value from 0 pin 
  tag.setScale(0,1023,0,5);//setup scale
  tag.setDeadband(0.1);//setup deadband
  TagCloud tagcloud; //init tagcloud
  tagcloud.unit = "V"; //setup unit value
  tagcloud.description="Voltage";//description
  tagcloud.viewtype = VIEW_PROGRESS;//choose progress bar view type
  tagcloud.icon = "speed"; //choose icon 'speed'
  tagcloud.minvalue = 0; //minimum value for progress bar
  tagcloud.maxvalue = 5; //maximum value for progress bar
  tagcloud.color1 = ColorRange(0, 5, WHITE); //color for foreground
  tagcloud.bgcolor1 = ColorRange(0,2.5, GREEN);//colors for background
  tagcloud.bgcolor2 = ColorRange(2.5, 5, RED);
  cloudclient.addTag(tag, tagcloud); // bind tag to the cloud. In the loop every timer period (default 1000ms) pin be readed and send to the cloud if the value is changed
  
}

void loop(){    
  if (cloudclient.run());//every cycle request pins and if the value is changed send to the Tesla Cloud. Also if new value comes from the Cloud it will be written into the output tag.
}
```
<a id="result"></a>
## Result
![image](https://user-images.githubusercontent.com/29060915/215411776-aa40a65b-ef7b-40e4-93d7-b711077a91a0.png)
![image](https://user-images.githubusercontent.com/29060915/215413026-55c0603b-a3c2-453f-92fe-71f05ae0f599.png)

