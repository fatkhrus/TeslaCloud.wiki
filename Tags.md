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

> History (it's used only if you setup File System)
* Enable - set up if you want to store current tag's values in history files.
* Storage period - storage period for history data.

> Tag card
* Enable - set up if you want to use Tag card for representing tag's values.
* View type - set up view type for the card (VALUE, CIRPROGRESS, PROGRESS, ICON, BUTTON, INPUT, SLIDER, KNOB).
* Description - description of the tag card's value.
* Unit - unit of the tag's value.
* Icon - icon of the tag's card.
* Color1 - color range for the foreground color of the tag's card.
* Color2 - color range for the foreground color of the tag's card.
* Background Color1 - color range for the background color of the tag's card.
* Background Color2 - color range for the background color of the tag's card.


