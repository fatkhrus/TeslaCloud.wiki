# Files (Only for ESP)

It's possible to use part of the Flash memory for storing some user files. It's recommended to have experience with esp8266/32 Flash memory: SPIFFS/LittleFS libraries, File class.
> According to the documentation, the SPIFFS file system is deprecated and LittleFS is recommended. On esp32, this library is built into the kernel on current version.

We've changed bit a code for Web settings to have possibilities to works with files:
```cpp
#include "TeslaCloud.h"
#include "WebSettings.h"
#include <LittleFS.h> //include LittleFS library

TeslaCloud cloudclient; //setup cloudclient
WebSettings websettings; //setup WEB settings

void setup() {
  delay(1000);
  Serial.begin(115200);
  if (!LittleFS.begin()) Serial.println("FS Error"); // begin LittleFS
  websettings.setTeslaCloud(&cloudclient); //bind cloud client and WEB settings
  cloudclient.setFS(&LittleFS); // set LittleFS for the current cloud client
  cloudclient.connect();  //connect cloud client
   websettings.init();  //initializi web settings
 
}
void loop() {
  websettings.tick();  //making request to web interface every cycle
  cloudclient.run();
}
```
After uploading this code on your device you can see Files tab: 
![image](https://user-images.githubusercontent.com/29060915/215473875-d54ed83c-53bc-4fce-9b4b-3ef3aff3ba7c.png)

# Files possibilities

* On the root folder you can upload Screens ([exported in json format from TeslaSCADA IDE](https://teslascada.com/HTML/screens.html). You can use them if you don't want to have TeslaSCADA2 Runtime permanently running. Screens will be uploaded from this ESP device if you enable Screen file menu and setup Main screen (optional).
