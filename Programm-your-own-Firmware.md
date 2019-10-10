In this tutorial we use the [Arduino IDE](https://www.arduino.cc/en/Main/Software) to programm the firmware. There are two different Microcontrollers that ships with the Andino X1: ATmega168 (Devices with version =< 201903xxx) or ATmega328 (Devices with version > 201903xxx). 
#### 1. Preparing the IDE
For both versions you need to choose in the menu ``Tools`` as the Board ``Arduino Pro or Mini``. Then choose ``ATmega168 (3.3V, 8MHz)`` or ``ATmega328 (3.3V, 8MHz)`` as the processor depending on the version. 
<p style="text-align:center;"><img src="img/arduino-settings-both.webp"  style="width:100%;height:auto;"></p>

#### 2. Preparing the Microcontroller
To Flash a new firmware on the microcontroller from your PC you need to set the Jumper to USB. Refer to the images below for the correct jumper settings.
<p style="text-align:center;"><img src="img/jumper2.webp"  style="width:100%;height:auto;"></p>
<p style="text-align:center;"><img src="img/jumper.webp"  style="width:100%;height:auto;"></p>

**Attention:** If you are **finished with programming** and **tested** the firmware you need to set the jumpers back to the Raspberry Pi configuration.

#### 3. Programming
To use the pins you must set Pin definitions in the programm. An example use of the in- and output pins are in the following code section:
```cpp
#define IN_1       7 // PD7  
#define IN_1_PORT  PIND
#define IN_1_PIN   7

#define IN_2       6 // PD6
#define IN_2_PORT  PIND
#define IN_2_PIN   6

#define OUT_1     14 // PC0 analog 0  
#define OUT_2     15 // PC1 analog 1  

void setup() 
{
    //set input pins and output pins
	pinMode(IN_1,INPUT);   
	digitalWrite(IN_1, HIGH); // activate pull up resistor  	
	pinMode(IN_2,INPUT);   
	digitalWrite(IN_2, HIGH); // activate pull up resistor  
	pinMode(OUT_1,OUTPUT);  
	pinMode(OUT_2,OUTPUT);  
}

//Do some other stuff...

void loop()
{
    //Maybe some other instructions...

    //
    digitalWrite(OUT_1, 1);
    digitalWrite(OUT_1, 0);
    digitalWrite(OUT_2, 1);
    digitalWrite(OUT_2, 0);

    //check for incoming signals
    if( bitRead( IN_1_PORT, IN_1_PIN ) )
    {
        //Do stuff
    }
}
```
The complete pin layout is in the next picture. Note that you can use the in- and output pins A to E to ge/send data (or signals) from/to an external device.
 <img src="img/extension.webp">
