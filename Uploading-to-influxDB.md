Note to APHA users:  This wiki reflects some changes that are not yet in the ALPHA release.  Specifically those relating to the units specification of the field-values.  It's a work in progress and will be done before this functionality advances beyond ALPHA.

******************************************************************************************************************

influxDB is a fast open-source time-series database package that runs on a variety of platforms and is also available from several vendors as a managed fully hosted service.  As part of their "TICK" stack, InfluxData provides tools to facilitate collecting data from a variety of sources, as well as tools for infrastructure monitoring, alert management, data visualization, and database management. The popular grafana visualization tools also work well with influxDB.  More information available [here](https://docs.influxdata.com/).

IoTaWatt fully supports the influxDB HTTP API for sending data to influxDB at a specific interval of 5 seconds to one hour. Like other similar IoTaWatt services, continuity of updates is maintained despite outages that may interrupt the communications.

This tutorial assumes you have established your own instance of influxDB or subscribed to a hosted service.  It does not attempt to explain how to install or use influx or any of the related visualization tools.  There's a whole universe of enthusiastic users at the [influxData](https://community.influxdata.com/) forum where you can get help with anything and everything.

To configure the influxDB upload service in IoTaWatt, select it from the WebServer tab of the Setup menu.

![select influxDB](https://iotawatt.com/Images/wiki/selectInfluxDB.PNG)

The **Add influxDB Service** menu appears:

![add influxDB](https://iotawatt.com/Images/wiki/addInfluxDB.png)

Here you specify what you want IoTaWatt to upload.

**post interval** is the number of seconds that each data point will represent. The tradeoff is between higher resolution (small interval) and minimizing the storage requirement of the data over time (larger interval). IoTaWatt accepts any value from 5 seconds to 3600 seconds (1 hour), in 5 second increments. Although not a strict requirement, it's best to use a number that is an even factor or multiple of one minute: 5, 10, 15, 20, 30, 60, 120, etc.

**bulk send** is the number of interval postings to aggregate into a single HTTP request. Specifying 1 will send a data packet to influxDB at each interval. If your interval is 5 or 10, it will send a packet every 5 or 10 seconds. That's fairly inefficient and can be problematic when there are internet connectivity issues. By specifying a larger bulk send, IoTaWatt will aggregate the posting data for the specified number of intervals and send the data in one packet. For instance if your interval is 10 seconds, specifying bulk send = 6 will cause data to be sent every 60 seconds. Large bulk send values will cause any real-time dashboards to update less frequently, so you should strike a balance. IoTaWatt keeps all of the data in the SD data log, so there is no risk of losing data by using this feature. Should there be any failure to deliver, IoTaWatt will pick up with the last successful posting when the problem is resolved.

**server URL** This is the URL of the influxDB server. The url must begin with http:// (not https://). The url may contain a domain name address or an IP address.  The :port number is optional and defaults to 8086.

**database** is the name of the influxDB _database_ that you should have created to be the repository for the IoTaWatt data.

**measurement** is the name that you assign to the _measurement_ that IoTaWatt will be posting. All of the data that is uploaded at each specified interval will be part of a single measurement that begins with this identifier.

**username/password**  are optional.  If specified, IoTaWatt will include standard authorization header with these credentials.

**tag-set** is a collection of optional user specified tag-key/tag-value pairs that will be included as part of each measurement. The influx documentation somewhat explains them [here](https://docs.influxdata.com/influxdb/v1.5/concepts/key_concepts/#tag-set).  Basically, these tags each produce a table index that can be helpful in increasing the performance of data retrieval.  The first tag-set is a special case for IoTaWatt, and if specified, is used to uniquely identify the last measurement from this device so that upload can resume seamlessly.  If this is the only device that will be posting to the measurement specified above, that is sufficient for recovery, otherwise, a unique identifier for this device should be included as the first entry in a tag-set.

edit an existing tag by clicking on it's associated edit button, or add a new one with the add button.
![add tag-set](https://iotawatt.com/Images/wiki/addTagSet.png)

**field-set** is the collection data _fields_ that you want to upload as part of the _measurement_. The editor uses the same "calculator" interface that is used create a script to generate the data using the various IoTaWatt inputs. Each field-key is the name entered in the calculator name specification, and the associated field-value is the result produced by the calculator script. At least one field must be specified.

The units of the field set defaults to watts. Other recognized units are listed here. The units specification can cause different data to result from the same script.  For instance specifying wH vs watts will cause the input values used in the script to be wH or watts.
* watts
* volts
* VA
* pf
* Hz
* kW
* wH
* kWh

The server will be started or restarted when a new or edited configuration is saved, as the case may be.  When starting the service, IoTaWatt queries the influx database for the last [most recent] measurement[+tag] that was posted.  If one is found, posting resumes from that point.  If none is found, IoTaWatt will upload start uploading the past week's data.  This may take awhile depending on the size of your measurements and the interval that you specified.

Should you wish to begin uploading a new set of measurements[+tag] starting at a different date/time, simply add a priming measurement to the database with that time before starting the upload service for the first time with that measurement[+tag].

To stop the service, delete it.

