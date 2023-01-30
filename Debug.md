# Debug(Only for ESP)
It's possible to monitor debug information by using Web interface. For this purposes you have to setup at the beginning of the sketch:
```cpp
#define DEBUG
```
And use:
```cpp
void setDebugMessage(String msg);
```
By default you can see protocol messages: 
![image](https://user-images.githubusercontent.com/29060915/215465948-ebe2c901-97f8-43e1-99eb-2a2f01bbba06.png)

