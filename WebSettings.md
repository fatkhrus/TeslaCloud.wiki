# WebSettings (Only for ESP)
It's possible to make all settings for the device by using WEB interface. It's possible only for ESP devices because it takes a lot of memory. All settings are saved in the EEPROM and after making some settings you can turn it off.

## Content
- [Initialization](#init)
- [Example](#example)

<a id="init"></a>
## Initialization
```cpp
#include "WebSettings.h"

WebSettings websettings; //setup WEB settings

void setup() {
  websettings.init();  //initializi web settings
}
void loop() {
  websettings.tick();  //making request to web interface every cycle
}

```
<a id="example"></a>
## Example
```cpp
#include "TeslaCloud.h"
#include "WebSettings.h"

TeslaCloud cloudclient; //setup cloudclient
WebSettings websettings; //setup WEB settings

void setup() {
  websettings.setTeslaCloud(&cloudclient); //bind cloud client and WEB settings
  cloudclient.connect();  //connect cloud client
  websettings.init();  //initializi web settings
}
void loop() {
  websettings.tick();  //making request to web interface every cycle
  cloudclient.run();
}
```
