This extension provides an interface via the RS232 UART to a LoRaWAN modem. Its external connection is like the [Dual Channel RS232 Extension](https://github.com/andino-systems/Andino-X1/wiki/Dual-Channel-RS232-Extension) but it can be jumpered to a internal connection.

<div style="text-align:center;"><img src="img/rs232-wan-pcb.png" style="height:auto;"></div>

### Prerequisites
Please [install the SC16IS752 overlay](https://github.com/andino-systems/Andino-X1/wiki/Install-SC16IS752-overlay) before you progress further if not already.

### Connectors
If the jumper is *closed*, the second UARTs RxD is wired to the **external** screw terminal. Then the layout on the screw terminal is the same as in the [Dual Channel RS232 Extension](https://github.com/andino-systems/Andino-X1/wiki/Dual-Channel-RS232-Extension). 

If the jumper is *open*, the second UARTs RxD is wired to the **internal** connector, i.e. to the LoRaWAN/2G/4G modem. In the picture below you can see the pin layout.

<div style="text-align:center;"><img src="img/internal-connector.png" style="height:auto;"></div>

### Connecting LoRaWAN to the Raspberry Pi with Andino X1
The Lora Modem is connected via the internal RS232 Connector to the /dev/ttySC1. Refer to the section [Connectors](https://github.com/andino-systems/Andino-X1/wiki/LoRaWAN,-2G-und-4G-Extension) above for more information.
The Reset of the Modem can be controlled via the RTS Line. By default this line is cut so the Modem runs on Power On (see picture below). If you like to control the reset via RTS you need to replace the cable.

<div style="text-align:center;"><img src="img/rs2483-reset-line.png" style="width:50%;height:auto;"></div>
