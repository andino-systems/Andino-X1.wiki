This extension provides an interface via the RS232 UART to a LoRaWAN, 2G or 4G modem. Its external connection is like the [Dual Channel RS232 Extension](https://github.com/andino-systems/Andino-X1/wiki/Dual-Channel-RS232-Extension) but it can be jumpered to a internal connection. **You can find it in our shop: [X1 with LoRaWAN-Modem](https://andino.shop/p/andino-x1-mit-raspberry-pi-3-b-lorawan-heatsink-und-rtc), [X1 with 2G-Modem](https://andino.shop/p/andino-x1-mit-raspberry-pi-3-b-2g-modem-heatsink-und-rtc) and [X1 with 4G/LTE-Modem](https://andino.shop/p/andino-x1-mit-raspberry-pi-3-b-4g-lte-modem-heatsink-und-rtc).**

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

### Testing the modem and porgramming(/scripting) with it 
You can find some example python scripts in [this folder](https://github.com/andino-systems/Andino-X1/tree/master/doc/RS232_LoraWAN_2G_4G/LoraWAN) of the repository. You can test the modem with a simple python script:
```python
#!/usr/bin/python
# -*- encoding: utf-8 -*-
import time
import serial

def send(data):
   p = serial.Serial("/dev/ttySC1" , 57600, rtscts=False )
   p.setRTS(False)
   time.sleep(2)
   p.write(data+"\x0d\x0a")
   data.rstrip()
   print(data)
   time.sleep(2)
   rdata=p.readline()
   rdata=rdata[:-1]
   print rdata

send("sys reset")

time.sleep(1)

send("mac get deveui")
```
And then, in a new terminal, you can get the eui from the device:
```bash
$ python get-deveui.py
sys reset
RN2483 1.0.4 Oct 12 2017 14:59:25
mac get deveui
0004A30B002544A2
```

