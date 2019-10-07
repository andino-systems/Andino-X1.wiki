## Add the Driver for the RTC DS3231
This section gives a configuration to replace the hardware clock of the Raspberry Pi with the RTC DS3231 on the BaseBoard.
When installing the RTC, please note to skip the first pin. The RTC starts at PIN 2 (3.3 Volt). Otherwise the RTC will be destroyed.

<img src="img/install-rtc.png" style="margin:10px;clear:both;width:400px">

Enable I2C and add the Module the RTC DS3231
```bash
sudo nano /boot/config.txt
```
uncomment dtparam=i2c_arm=on and add the dtoverlay=i2c-rtc,ds3231

	dtparam=i2c_arm=on
	#dtparam=i2s=on
	#dtparam=spi=on
	dtoverlay=i2c-rtc,ds3231

Execute this
```bash
sudo -s
chmod +x /etc/rc.local 
apt-get install -y i2c-tools
apt-get purge -y fake-hwclock 
apt-get remove fake-hwclock -y 
dpkg --purge fake-hwclock 
rm -f /etc/adjtime. 
cp /usr/share/zoneinfo/Europe/Berlin /etc/localtime
ln -s /home/pi/bin/ntp2hwclock.sh /etc/cron.hourly/ntp2hwclock
sudo reboot now
```
After reboot test this RTC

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
With the following command we write the current system time in the RTC and write it to the console output.
```bash
hwchwclock -w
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