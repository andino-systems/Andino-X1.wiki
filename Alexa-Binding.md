# Alexa Binding
For this binding you need to have following requirements:
- openHAB Cloud Connector configured using myopenHAB.org 
- Amazon account
- Amazon Echo or an other Alexa device configured to use
- openHAB skill installed

### Connecting Alexa to openHAB
1. As usual, the first step is to install the binding: ``Add-ons``->``Bindings``, search for ``Amazon Echo Control Binding`` and install it.
2. Now you need to add two things from ``Amazon Echo Control Binding``: Amazon account and Amazon Echo. Add them and configure them.
3. Great now you can control Alexa from the openHAB panel.

### Controlling devices with Alexa
What whould be a speech assitant without controlling devices with your speech? Well you'd think, why do I install the Binding then anyways. :-)
Of course you can controll nearly any device with Alexa. Unfortunately you can't configure it from the PaperUI. You have to create a file in the RasPi itself. 
Before we start, you need the channel of your device. 
1. Got ``Configuration``->``Things`` and choose the device you want to control.
2. In the section ``Channels`` copy the channel identifier you want to control. In the picture I choose the marked channel from a KNX device:
<img src="img/channels.PNG"  style="width:60%;height:auto;">

Now that we have the channel identifier, we can add it:
1. Ssh in the raspi. If you flashed the openhabian image you can do it with ``ssh openhabian@openhab``
2. ``cd $OPENHAB_CONF/items/`` - $OPENHAB_CONF is usually in /etc/openhab2/
3. ``touch some_name.items && nano some_name.items`` to create and edit a ``*.items`` file. You can choose a abritary name.
    1. There are many different settings, refer to the [documentation](https://www.openhab.org/docs/ecosystem/alexa/#amazon-alexa-skill) to see which you can make.
    2. To define a simple switch to turn lights on/off, we need to add the following line:
    ``Switch <some_tag> "<name_of_control>" [ "Lighting" ] { channel="<channel-identifier>" }``, where ``<some_tag>`` is some id, ``<name_of_control>`` the name you say to alexa and ``<channel-identifier>`` is the identifier from above
    For example, it would be then: ``Switch SwitchTest "Light" [ "Lighting" ] { channel="knx:device:ae138d01:channelA" }``
    3. Save and close the file.
4. Now you configured your file, a device must pop up in the alexa app if you search for devices and you can add the device to Alexa. If you now say ``Alexa, turn the Light on``, she should do it.