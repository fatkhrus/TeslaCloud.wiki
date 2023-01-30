#Tag description
This page describes how to setup Tag in your sketch.

## Content
- [Initialization](#init)
- [Usage](#usage)
- [Example](#example)

<a id="init"></a>
## Initialization
```cpp
Tag tag; // default init
Tag tag(name);//setup tag with name. This name is used in the Tesla Cloud
Tag tag(name, pin, mode, pintype = DIGITAL_PIN);//setup name of the tag, pin of the device, mode (INPUT, OUTPUT, INPUT_PULLUP, INPUT_PULLDOWN(FOR ESP32 ONLY)), pintype (DIGITAL_PIN or ANALOG_PIN).
```
<a id="usage"></a>
## Usage
```cpp
float readFromDevice();// return value of the tag from setup pin
void write(mString<TAGVALUE_SIZE> value);// write value to setup pin
void setPinMode(uint8_t pin, uint8_t mode);// set pin mode for the tag's pin, 0:VIRTUAL, 1:INPUT, 2:OUTPUT, 3:INPUT_PULLUP, 4:INPUT_PULLDOWN
void setScale(int rawmin, int rawmax, float eumin, float eumax, float offset=0);//set scale for analog input pins. For example if analog input pin can //be 0...1023 and you need 0...5V output you have to setup tag.setScale(0,1024,0,5);
void setDeadband(float deadband);//if you don't want set deadband for the analog value use this function

```
### Requirements
- You need to call `run()` for the instance of teslacloud in the main loop of the program `loop()`, it synchronizes communication with Tesla Cloud according to its timer and requests tag's value every cycle

```
<a id="example"></a>
## Example
```cpp
// example read pins from the ESP and send it to the Tesla Cloud
// get other tag's value and write it to ESP other pin.

#include "TeslaCloud.h"

const char* ssid="ssid"; //your router's ssid
const char* password = "password"; //your router's password
TeslaCloud cloudclient("username","password",1); //create cloud client with username, password of Tesla Cloud account and deviceid

void setup(){
  Serial.begin(115200);
 
  
  cloudclient.connect(ssid, password); //connect to Wi-Fi by using ssid and password
  
  Tag tag("BUT", 7, INPUT_PULLUP); //setup tag with name "BUT" for reading value from 7 pin 
  cloudclient.addTag(tag); // bind tag to the cloud. In the loop every timer period (default 1000ms) pin be readed and send to the cloud if the value is changed
  
   Tag tag2("L3", 3, OUTPUT, ANALOG_PIN); //setup tag with name "L3" for writing value to 3 pin
  cloudclient.addTag(tag2); // bind tag the cloud
}

void loop(){    
  if (cloudclient.run());//every cycle request pins and if the value is changed send to the Tesla Cloud. Also if new value comes from the Cloud it will be written into the output tag.
}
```
