For extensions, like the RS232 extension, which map to other serial ports on the RasPi, it is necessary to install an overlay. You can either install it from the dts file:
```bash
wget https://raw.githubusercontent.com/andino-systems/Andino-X1/master/doc/RS232/Raspberry/sc16is752-spi0.dts
wget https://raw.githubusercontent.com/andino-systems/Andino-X1/master/doc/RS232/Raspberry/makedts.sh
chmod +x makedts.sh
./makedts
```
or alternatively download the dtbo file and copy it to the overlays:
```bash
wget https://github.com/andino-systems/Andino-X1/blob/master/doc/RS232/Raspberry/sc16is752-spi0.dtbo
sudo cp ./sc16is752-spi0.dtbo /boot/overlays/
```
Now append in ```/boot/config.txt``` the following parameters:
```bash
dtparam=spi=on
dtoverlay=spi0-cs,cs0_pin=8,cs1_pin=12
dtoverlay=sc16is752-spi0,int_pin=7
```
Finally reboot the RasPi with ``sudo reboot`` and check if ``/dev/ttySC0`` and ``/dev/ttySC1`` are available.

### More information and problems
- For more information about device tree, overlays and parameters you can visit the [documentation of raspi](https://www.raspberrypi.org/documentation/configuration/device-tree.md). 
- For problems with the device tree of the SC16IS752 you can do a ``sudo rpi-update`` (and ``sudo reboot``) or you can look at [this thread](https://www.raspberrypi.org/forums/viewtopic.php?t=146908&p=1083915#p1024636) for more help. 


