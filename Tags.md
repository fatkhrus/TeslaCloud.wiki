## Tags

On this tab you can setup tag properties and TagCloud properties. When you choose this tab you can see: 
![image](https://user-images.githubusercontent.com/29060915/215458524-7fcb745d-1393-4a41-86ca-2b168b08a3c5.png)

Where:
> Settings
* Name - name of the tag.
* Mode - mode of the tag (VIRTUAL, INPUT, OUTPUT, INPUT_PULLUP, INPUT_PULLDOW).
* Pin - number of the pin.
* Type - type of the pin (DIGITAL or ANALOG).
* Scale - scale of the analog pin. It's equal (eumax - eumin)/(rawmax - rawmin).
* Offset - offset of the analog value. Tag's value will be equal value+offset.
* Deadband - deadband of the value. When read value - previous value will be greater than deadband value will be sent to Tesla Cloud.
