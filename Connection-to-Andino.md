# Connection to Andino
If you want a simple connection to the peripherals from the Andino X1, you can do it with a serial binding.
To add a device you can use a items file to add them. For example the build-in ATMega328 can be added like this:

1. Create and edit a new ``*.items`` file (abritary name) in the ``$OPENHAB_CONF/items/`` folder.
2. Write some entry and attach ``{ serial="/dev/ttyAMA0" }`` at the end, e.g.:
``String AndinoX1 "MCU Output" { serial="/dev/ttyAMA0" }``
3. Now you can use it, e.g. choose the item at the HABpanel. 

Follow [this](https://www.openhab.org/addons/bindings/serial1/) tutorial for more information about serial devices.