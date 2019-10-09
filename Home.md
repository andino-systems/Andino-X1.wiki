
Welcome to the Andino X1 Wiki!

You can find in this wiki information about the Andino X1. 

**Currently the wiki is under construction. You can find other documentation in the repository.**

## What is the Andino X1?
<p style="text-align:center;"><img src="img/Andino-X1-Raspberry-Pi-in-der-industrie.webp"  style="width:60%;height:auto;"></p>

The [Andino X1][1] is a microcontroller board for the Raspberry Pi in a DIN-rail housing for installation in a control cabinet. It is used to adapt digital inputs and outputs for a voltage of 24 V. The X1 has its own microcontroller for precise signal preprocessing and adaptation of signal generators and actuators. It also contains a Raspberry Pi (2/3). The inputs and outputs as well as the power supply of the Pi are optimally protected. It ships with two inputs and two relay outputs. Communication between the microcontroller and the Pi takes place via an UART interface.  

### Raspberry Pi compatible 
The 40-pin connector from the Andino X1 BaseBoard is compatible with Raspberry Pi 2 B and Raspberry Pi 3. The sensitive GPIO pins of the Raspberry Pi are protected from surge or other damaging effects.

### Arduino compatible 
The Atmel microcontroller of the Andino X1 comes with an Arduino-compatible bootloader. The combination of Arduino and Raspberry Pi on the Andino X1 is ideally suited for use in home automation and sensor technology, as well as in more demanding industrial automation applications. The strengths of both boards complement each other perfectly. While the single-board computer Raspberry Pi can perform complex tasks (e.g. hosting of database and WebServer) as a full-value computer, the Arduino microcontroller can take care of the fast signal pre-processing. The Atmel Controller communicates via UART with the Pi. The microcontroller can be programmed via USB and an Arduino compatible IDE (e.g. [Arduino IDE](https://www.arduino.cc/en/main/software) or alternatively from the integrated Raspberry.

### Integrated power supply 
The X1 board has a 9-24V wide-range DC input with reverse polarity protection. Powerful, reliable, stable power supply: 5 Volt, 2.6 Amp – enough power for the Raspberry, your USB hardware and customer-specific adaptation. The integrated EMC protection circuits protect the Pi from voltage surges and current surges on the supply line.

### 8 Bit Microcontroller 
Programmable 8-bit microcontroller (Atmega 168 8Mhz) for adapting the inputs and outputs. Accurate and reliable detection of digital and analog signals.

### Galvanically isolated 
The X1 board has two electrically isolated inputs (up to 5kV isolated) as well as two relay outputs for 42 volts and 1 amp. The IO is controlled by a microcontroller. Further GPIO of the Raspberry Pi as well as IO of the Microcontroller are led on an internal pin header. This makes it possible to bring own adaptations to the screw terminals.

### Expandable
Via the SPI and the I2C interface of the Raspberry Pi, further hardware extensions can be connected and led to the free screw terminals. Thus, a stable, control cabinet-compatible wiring is possible. Further Interfaces: RS485 / RS422 (2/4 lines) (planed for Q1/2017) M-Bus (Meter Bus) Analog Input (e.g. via Microchip MCP3008) Digital Input

### Realtime Clock (RTC)
The integrated, battery-buffered RTC provides the correct time even if no NTP (time) server is available. The high-precision time chip DS3231 from Dallas Semiconductors is used. Due to the internal temperature compensation of the oscillator, the chip achieves a very high accuracy of ± 2ppm at 0 ° C to + 40 ° C.

[1]:https://andino.systems/andino-x1/
[2]:https://github.com/andino-systems/Andino-X1
[3]:https://github.com/andino-systems/Andino-X1/tree/master/doc/BaseBoard