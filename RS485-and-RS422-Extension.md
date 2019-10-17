**You can find the [RS485/RS422 Extension in our shop](https://andino.shop/p/andino-x1-mit-raspberry-pi-3-b-isolierter-rs485-rs422-heatsink-und-rtc).**

This Plugin for the [Andino X1](https://andino.shop/c/hardware-shop/andino-x1), provides a single channel, fully Isolated RS485 extension for the Raspberry Pi or the Arduino Controller. This PlugIn can be jumpered as a two wire, half duplex or as a four wire full duplex interface.

<p style="text-align:center;"><img src="img/rs485-extension-small-300x235.png"  style="width:60%;height:auto;"></p>

### Prerequisites
Do also an [Installation of the SC16IS752 overlay](https://github.com/andino-systems/Andino-X1/wiki/Install-SC16IS752-overlay) for that board.

### Overview
This Board is based on the SPI Uart from NXP [SC16IS752](https://www.nxp.com/docs/en/data-sheet/SC16IS752_SC16IS762.pdf?). The SPI Channel can be jumpered to the Raspberry Pi or the Arduino Controller. With the Arduino Controller time critical protocols can be implemented or a general pre processing of the data can be performed. In Half Duplex Mode the transmitter can be switched on by the application with the RTS signal or automatically by the Hardware (Auto Transmitter on).

### Connectors
The screw port is visible in the picture below. Port ``A`` and ``B`` are mapping to the port ``A`` and ``B`` of the RS485. Respective, port ``C`` and ``D`` are mapping to port ``Z`` and ``Y`` of the RS422. Lastly, port ``E`` is a 100 ohm GND connection.
<p style="text-align:center;"><img src="img/RS485_RS422.png"  style="width:60%;height:auto;"></p>

The jumper configuration on extension is in following table defined. 

<p style="text-align:center;"><img src="img/RS485-jumper.png"  style="width:100%;height:auto;"></p>