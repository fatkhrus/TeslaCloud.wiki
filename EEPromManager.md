# EEPromManager (Only for ESP)
After using Web settings you can remove its from your sketch (because it takes a lot of memory) and load your settings by using EEPromManager.

## Content
- [Initialization](#init)
- [Example](#example)
- [Results](#results)

<a id="init"></a>
## Initialization
```cpp
#include "EEPromManager.h"

EEPromManager eeprom; //setup EEPromManager

void setup() {
 eeprom.fillTeslaCloud(&cloudclient);//fill Tesla cloud client's from EEPROM. Should be before connection
}

```
<a id="example"></a>
## Example
```cpp
#include "TeslaCloud.h"
//#include "WebSettings.h"
#include "EEPromManager.h"
#include <LittleFS.h>

TeslaCloud cloudclient; //setup cloudclient
//WebSettings websettings; //setup WEB settings
EEPromManager eeprom; //setup EEPromManager
void setup() {
  delay(1000);
  Serial.begin(115200);
  if (!LittleFS.begin()) Serial.println("FS Error");
 // websettings.setTeslaCloud(&cloudclient); //bind cloud client and WEB settings
 eeprom.fillTeslaCloud(&cloudclient);//fill Tesla cloud client's from EEPROM. Should be before connection

  cloudclient.setFS(&LittleFS);
  cloudclient.connect();  //connect cloud client
 //  websettings.init();  //initializi web settings
 
}
void loop() {
  //websettings.tick();  //making request to web interface every cycle
  cloudclient.run();
}
```
<a id="results"></a>
## Results

Aftet uploading this sketch on your device you'll get all your settings and run Tesla Cloud client, but have memore for your purposes.