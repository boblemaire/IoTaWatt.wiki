Successful startup will be indicated by a dull green glow on the LED.  If the LED is off, or blinking a three color sequence, see the [Troubleshooting](https://github.com/boblemaire/IoTaWatt/wiki/Troubleshooting) section.

After successful startup, you can connect to the device with your web browser to access the configuration app. Use the url: iotawatt.local, or if your device has been renamed, use that name.local.  The configuration app starts with a row of buttons:

![Config Main Menu](http://iotawatt.com/Images/wiki/main_menu.png)

Hover over Setup and then click Device in the dropdown menu.

![config device](http://iotawatt.com/Images/wiki/config_device1.png)

You can change the **Device name** to another 8 character name if you wish. If you have more than one IoTaWatt you will need to do this so that they have unique names. When you press save, the IoTaWatt will restart using the new name. From then on, [Device name].local will be the name that you will use to access the device from your browser, and the Device name will be the password that you must use to connect to the AP if configuring for a different WiFi network. 

Set your local **Time Zone** relative to UTC time.  All of the measurements are time stamped using UTC, but the log messages and various reporting apps will use this factor to show the data in local time.

**Auto-update Class** tells IotaWatt if you want to receive automatic updates of the firmware and what type of updates you are interested in.  The choices are:

* NONE - Do not Auto-update this device.
* MAJOR - only update major releases of the software.
* MINOR - update with minor releases.  More frequent but somewhat tested firmware. This is recommended.
* BETA - Latest production firmware.
* ALPHA - Recently released firmware with the latest features - and the latest bugs.

IotaWatt checks the IotaWatt.com site for new software regularly. The update process takes less than a minute. New firmware is authenticated with a digital signature from IotaWatt and installed automatically.

Click **save**. Your changes will be saved.   If you changed the name of your device, it will restart when you press save and you will need to restart the configuration application from [Device name].local.

The next step is checking the calibration of the voltage reference [Reference Voltage Calibration](https://github.com/boblemaire/IoTaWatt/wiki/Reference-Voltage-Calibration)