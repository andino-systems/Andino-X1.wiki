# KNX Binding in openHAB
A KNX Binding is really usefull with openhab, because you can connect literally all in a not so hard way. For example you can connect KNX to openHAB and controll KNX-devices with Alexa in openHAB. I assume in these steps, that you set up your KNX system already, e.g. programmed physical addresses, configured devices, programmed group addresses and so on.
#### Set up the connection
1. Firstly you need to go to ``Add-Ons``->``Bindings``, search for ``KNX Binding`` and install it. Refer to [KNX Binding Documentation](https://www.openhab.org/addons/bindings/knx/) for more information.
2. Then you need a bridge to the BUS. You can either use a FT1.2 serial interface or a KNX IP interface/router. 
#### Device connection
1. Go to ``Inbox``->``KNX Binding``->``KNX/IP Gateway``(or FT1.2 serial interface) and configure your Interface/Router. It should be then online after a few minutes.
2. To configure a device you need to go to ``Inbox``->``KNX Binding``->``KNX Device``
    1. Here choose your bridge, you configured previously.
    2. Then type in the physical address. 
3. If you set up your device correctly, it should be connecting after a few minutes, too.
#### Controlling the devices
To control something from openHAB, you need to configure channels. 
1. Go to ``Configuration``->``Things`` and click on your KNX device you want to configure. 
2. Besides the headline ``Channels`` there is a plus symbol. Click on that to configure a new channel.
    1. Now choose your channel type, e.g. if you want to switch a light on and off choose "Switch".
    2. Type in the group address of the actor/dimmer/button, you want to manipulate. 
    3. Give it a channel id of your choice (mandatory) and a label (optional).  
4. Great! Your device or your channel is now configured and you can control it from the Control-Panel.
