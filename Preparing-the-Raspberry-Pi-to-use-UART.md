This page gives a How-To guide to configure the Raspberry Pi to use UART from Base Board. 

### 1. Enable UART as /dev/ttyAMA0 or /dev/serial0
Edit ``/boot/config.txt`` with the editor of your choice:
```bash
sudo nano /boot/config.txt
```
And add the following on the end of the file:
```bash
enable_uart=1
dtoverlay=pi3-disable-bt-overlay 
dtoverlay=pi3-miniuart-bt
```

