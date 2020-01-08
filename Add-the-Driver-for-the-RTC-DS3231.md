This section gives a configuration to add the RTC DS3231 on the BaseBoard and configure it in the Raspberry Pi.
When installing the RTC, please note to skip the first pin. The RTC starts at PIN 2 (3.3 Volt). Refer to the picture below for the exact pin selection.
**Otherwise the RTC will be destroyed.** 

<p style="text-align:center;"><img src="img/install-rtc.png" style="width:70%;height:auto;"></p>

Enable I2C and add the RTC DS3231 module in ``/boot/config.txt`` with nano (or an other texteditor). Just uncomment dtparam=i2c_arm=on and add the dtoverlay=i2c-rtc,ds3231 to the boot configuration.

	dtparam=i2c_arm=on
	#dtparam=i2s=on
	#dtparam=spi=on
	dtoverlay=i2c-rtc,ds3231

Now type in the console the following commands. This will add a real hardware clock to the Raspbian and deletes the fake hardware clock which ships with the Raspbian. 
*You can find ``ntp2hwclock.sh`` script at the end of this page.* 
```bash
sudo -s #change to root for convenience
chmod +x /etc/rc.local  #make rc.local executeable
apt-get install -y i2c-tools #install i2c-tools for testing

#remove all of the fake-hwclock stuff
apt-get purge -y fake-hwclock 

#configure the real RTC
cp /usr/share/zoneinfo/Europe/Berlin /etc/localtime
wget https://raw.githubusercontent.com/andino-systems/Andino-X1/master/bin/ntp2hwclock.sh
mv ntp2hwclock.sh /home/pi/bin/
ln -s /home/pi/bin/ntp2hwclock.sh /etc/cron.hourly/ntp2hwclock
```
Before you reboot the raspberry make sure in the file ``/etc/modules`` the module ``i2c-dev`` is listed, like that:
```bash
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.

#...
i2c-dev
#...
```

After reboot you can test the RTC. With the ``i2c-tools`` you are able to detect the hardware.

```bash
pi@raspberrypi:~ $ i2cdetect -y 1

        0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- 68 -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
With the following command we write the current system time in the RTC and write it then to the console output.
```bash
hwclock -w
hwclock -r
```
This ``bash`` script sets the NTP Time to the HWClock if a NTP connection is established.
Place this script at ``/home/pi/bin/ntp2hwclock.sh`` to use it.

```bash
#!/bin/bash
# Location of logfile
LOGFILE="/usr/local/oeebox/etc/log/ntp.log"
if [ ! -f $LOGFILE ]; then
    touch $LOGFILE
fi

# Set the maximum allowed difference in seconds between Hw-Clock and Sys-Clock
maxDiffSec="2"
msgNoConnection="No connection to time-server"
msgConnection="Connection to time-server"

# Check for NTP connection
if ( ntpq -p | grep -q "^*"  ); then
    echo $msgConnection >> $LOGFILE
    echo "---------------------------------"  >> $LOGFILE
    secHwClock=$(sudo hwclock --debug | grep "^Hw clock time" | awk '{print $(NF-3)}')
    echo "HwClock: $secHwClock sec" >> $LOGFILE
    secSysClock=$(date +"%s")
    echo "SysClock: $secSysClock sec" >> $LOGFILE
    echo "---------------------------------" >> $LOGFILE
    secDiff=$(($secHwClock-$secSysClock))

    # Compute absolute value
    if ( echo $secDiff | grep -q "-" ); then
        secDiff=$(echo $secDiff | cut -d "-" -f 2)
    fi
    echo "Difference: $secDiff sec" >> $LOGFILE
    msgDiff="HwClock difference: $secDiff sec"

    if [ "$secDiff" -gt "$maxDiffSec" ] ; then
        echo "---------------------------------" >> $LOGFILE
        echo "The difference between Hw- and Sys-Clock is more than $maxDiffSec sec." >> $LOGFILE
        echo "Hw-Clock will be updated" >> $LOGFILE

        # Update hwclock from system clock
        sudo hwclock -w
        msgDiff="$msgDiff --> HW-Clock updated." >> $LOGFILE
    fi

    if !(awk '/./{line=$0} END{print line}' $LOGFILE | grep -q "$msgConnection") || [ "$secDiff" -gt "$maxDiffSec" ]; then
        echo $(date)": "$msgConnection". "$msgDiff >> $LOGFILE
    fi
else
    # No NTP connection
    echo $msgNoConnection

    if !(awk '/./{line=$0} END{print line}' $LOGFILE | grep -q "$msgNoConnection"); then
            echo $(date)": $msgNoConnection" >> $LOGFILE
    fi
fi
```