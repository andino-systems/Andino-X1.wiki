There are three extensions to set more inputs and relais. You can then choose in the serial interface between these extensions. With the command ``HARD <number>`` (when the standard firmware is running) you can choose between these extensions. 
- ``HARD 0``: No extension
- ``HARD 1``: 1 Input and 2 Relay Extension
- ``HARD 2``: 3 Inputs Extension
- ``HARD 3``: 5 Inputs Extension


<div style="text-align:center;"><img src="img/serial2.png" style="width:80%;height:auto;"></div>

### 1DI2DO Extension
The 1DI2DO extension adds 1 digital input and 2 digital relay output and allows then to use three digital inputs and four relay outputs in total. The Inputs are galvanically isolated to maximum 5kV.
<p style="text-align:center;"><img src="img/1in2out-shield.png" style="width:70%;height:auto;"></p>

#### Connectors
For this extension shield, the ports from the [Screw Terminal](https://github.com/andino-systems/Andino-X1/wiki/Extensions-for-the-Andino-X1#screw-terminal-connectors) specified as in the following picture. The ports A and B are for the additional one input (PD2) and C to E are for Relay 3 (PC5) and 4 (PB2).

<div style="text-align:center;"><img src="img/1DI2DO.png" style="width:80%;height:auto;"></div>

### 3DI Extension
This extends the BaseBoard with up to 3 Inputs. As the 1DI2DO extension, the 3DIO extension is galvanically isolated to maximum 5 kV.

#### Connectors
Likewise to the 1DI2DO the ports from the screw terminal are assigned as in the following picture. The ports A/B represent Input 3 (PC5),  
<div style="text-align:center;"><img src="img/3DI.png" style="width:80%;height:auto;"></div>

### 5DI Extension


#### Connectors
<div style="text-align:center;"><img src="img/5di.png" style="width:80%;height:auto;"></div>