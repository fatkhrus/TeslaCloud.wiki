# WebSettings (Only for ESP)
It's possible to make all settings for the device by using WEB interface. It's possible only for ESP devices because it takes a lot of memory. All settings are saved in the EEPROM and after making some settings you can turn it off.

## Content
- [Initialization](#init)
- [Example](#example)
- [Results](#results)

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
  cloudclient.connect();  //connection of the cloud client
  websettings.init();  //initialize web settings
}
void loop() {
  websettings.tick();  //making request to web interface every cycle
  cloudclient.run();
}
```
<a id="results"></a>
## Results
When you first start this example Wi-Fi is initialized like AP. You have to find "ESP WEB Config" point like in the picture:
![image](https://user-images.githubusercontent.com/29060915/215436616-09124447-7b30-4da7-9601-8f18f7b496df.png)
After connecting to this point you have to choose "192.168.1.1" IP address and you'll see this picture: 
![image](https://user-images.githubusercontent.com/29060915/215437597-70c27144-4d3a-4879-a5d3-addcd44e6d18.png)

About "Connections" tab you can read in the next page.

