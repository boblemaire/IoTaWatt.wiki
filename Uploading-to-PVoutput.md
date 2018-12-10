This is a work in progress.  Should be finished within a day.

PVOutput is a free service for sharing and comparing PV output data.  It is a worldwide catalog of installed PV sites containing details of location, output, capacity, and efficiency.  Individually, you can maintain data about the production of one or more sites along with voltage and consumption data.  There is also an ability to use the service to capture and report up to six additional data items with the ability to generate real-time alerts based on simple rules.  IoTaWatt supports uploading in both the basic free mode and the extended donator mode.

![Sample daily live data](https://iotawatt.com/Images/wiki/PVoutputDisplay.png)

But you don't need to have solar generation to use the service.  You can use it to upload consumption and voltage, as well as six more data sets in donator mode.  So lets look at how to set this up with IoTaWatt.

First, you should review the local time offset specified in your IoTaWatt.  IoTaWatt synchronizes with PVoutput using local time, including daylight time where applicable.  In the Setup/Device display of IoTaWatt, set the time offset for your _local standard time_, then if your locale observes daylight time (or summer time) check the _Allow Daylight Time_ box.

From your browser, follow the `register` link on the PVoutput.org login page or just click [here](https://pvoutput.org/register.jsp).  Enter a login ID, password, your email to setup an account, then go to the [settings](https://pvoutput.org/account.jsp) page.  Go through the items and select what is appropriate for your locale in terms of date/time format, decimal characters etc.  Pay particular attention to the timezone setting.  Your account must match the local time setting of your IoTaWatt.  Click **Save** at the bottom and your account is setup. Note that this page is where you will find your API Key, which is one of the few things you will need to specify in the IoTaWatt setup.

Now click on the `Add System` link under `Registered Systems` at the bottom of the page. You really don't need to enter much here to get started.  The `System Name` should be something meaningful to you, but if you want to allow your PV data to be public, you might consider using a something that is not personally identifying.  If you have no solar, you can check the `Energy Consumption Only` box.  If you have solar and you fill in the details about your setup, PVoutput will report your efficiency and be able to compare that to similar systems.

Under Live Settings, set the interval to 5 minutes and double check that the timezone matches what you have set in IoTaWatt.   Click **Save**. Note the `System ID`.  IoTaWatt will need to know that.

It's time to configure IoTaWatt to upload to the new account.  From within the IoTaWatt configuration app, click Setup/Web Server and then select PVoutput from the dropdown menu.

![PVoutput Add](https://iotawatt.com/Images/wiki/PVoutputAdd_0.png)  

Copy and paste the `API Key` and `System Id` from the PVoutput system page.  For now, set `upload history from` to a recent date like yesterday. Do not check the `Reload History` box.

All that's left is to specify the data to upload. Under **Status Outputs**, click the `Add` button.

![Add Status](https://iotawatt.com/Images/wiki/PVoutputAddStatus.PNG)

As you can see, it's the standard calculator/script interface.  The illustration shows the dropdown menu associated with the name.  There are nine data items that can be uploaded.  Of the nine, `generation`, `consumption`, and `voltage `are standard.  The six `extended_1(v7)` through `extended_6(v12)` entries are additional data that can be uploaded in donation mode. At a minimum, you will need to configure either generation, consumption or both.

generation Specify this if you have a solar PV system.  Select the IoTaWatt input that measures your inverter output.
consumption is the amount of power you use, as a positive number






