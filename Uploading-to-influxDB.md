influxDB is a fast open-source time-series database package that runs on a variety of platforms and is also available from several vendors as a fully managed hosted service.  As part of their "TICK" stack, InfluxData provides tools to facilitate collecting data from a variety of sources, as well as tools for infrastructure monitoring, alert management, data visualization, and database management.  More information available [here](https://docs.influxdata.com/).

IoTaWatt fully supports the influxDB HTTP API for sending data to an instance of influxDB at a specific interval from 5 seconds to one hour. Like other similar services, IoTaWatt will maintain continuity of updates despite outages that may interrupt the communications for any length of time.

This tutorial assumes you have established your own instance of influxDB or subscribed to a hosted service.  It does not attempt to explain how to install or use influx or any of the related visualization tools.  There's a whole universe of enthusiastic users at the [influxData](https://community.influxdata.com/) forum where you can help with anything and everything.

To configure the influxDB upload service in IoTaWatt, select it from the WebServer tab of the Setup menu.
[select influxDB](http://iotawatt.com/Images/wiki/selectInfluxDB.PNG) 
