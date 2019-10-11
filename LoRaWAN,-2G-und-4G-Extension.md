This extension provides an interface via the RS232 UART to a LoRaWAN modem. Its external connection is like the [Dual Channel RS232 Extension](https://github.com/andino-systems/Andino-X1/wiki/Dual-Channel-RS232-Extension) but it can be jumpered to a external connection.

<div style="text-align:center;"><img src="img/rs232-wan-pcb.png" style="height:auto;"></div>

### Connectors
If the jumper is *closed*, the second UARTs RxD is wired to the **external** screw terminal. Then the layout on the screw terminal is the same as in the [Dual Channel RS232 Extension](https://github.com/andino-systems/Andino-X1/wiki/Dual-Channel-RS232-Extension). 
If the jumper is *open*, the second UARTs RxD is wired to the **internal** connector, i.e. to the LoRaWAN/2G/4G modem. In the picture below you can see the pin layout.

<div style="text-align:center;"><img src="img/internal-connector.png" style="height:auto;"></div>