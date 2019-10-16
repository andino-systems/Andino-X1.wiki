In this section you can find information about the extensions of the Andino-X1 BaseBoard. The following extensions are available:
- 1 Input and 2 Relay Extension
- 3 Inputs Extension
- 5 Inputs Extension
- CAN Bus Extension
- Dual RS232 Extension
- LoRaWAN, 2G and 4G Extension
- RaZberry Extension
- RS485 / RS422 Extension

### Screw terminal connectors
In this picture you can see the screw terminal for the connectors. There are 5 ports for I/O (A to E) and 2 for the power source. 

<p style="text-align:center;"><img src="img/extension-connector-small.png" style="width:60%;height:auto;"></p>

### Schemantics
If you also want to see the schemantics of the boards, you can look at [this folder](https://github.com/andino-systems/Andino-X1/tree/master/doc/Schematics) in the repo.

### Note for the 1DIDO, 3DI and 5DI extensions 
There are three extensions to set more inputs and relais. You can then choose in the serial interface between these extensions. With the command ``HARD <number>`` when the [standard firmware](https://github.com/andino-systems/Andino-X1/tree/master/src/firmware/counting) is running you can choose between these extensions. 
- ``HARD 0``: No extension
- ``HARD 1``: 1 Input and 2 Relay Extension
- ``HARD 2``: 3 Inputs Extension
- ``HARD 3``: 5 Inputs Extension


<div style="text-align:center;"><img src="img/serial2.png" style="width:80%;height:auto;"></div>