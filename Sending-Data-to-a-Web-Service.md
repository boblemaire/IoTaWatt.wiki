As a standalone unit, IoTaWatt is a very capable data logger with an integrated web server/API interface that can provide real-time as well as historical data using the provided graph interface or otherwise to any web connected client. That said, there are limitations in that queries can take several seconds and the web server currently works with locally connected clients on the same WiFi network and requires port forwarding and dynamic DNS to access from outside. There is also a chance that the local datalogs could be lost along with all of the accumulated history and there is no local backup capability yet.

There are cloud based services available that will store uploaded data logger information and present that data to client applications across the internet. IoTaWatt has the capability to upload its data to those servers while still maintaining all of its own local logging and reporting capabilities.

As of this writing, IotaWatt supports three such web based services: [PVoutput](https://pvoutput.org), influxDB and Emoncms.  They are described in more detail on their respective pages that follow.  PVoutput is a global repository of PV sites with a comparative analysis tools and grouping capabilities.

IoTaWatt can support multiple upload services simultaneously, so it's not necessary to sacrifice uploading to an influxDB database in order to participate in the PVoutput project.

To initiate configuration of any web server, select the Setup Web Server tab and select a server you would like to use from the dropdown list. If you previously configured a web service and wish to discontinue reporting there, select it and then delete it.

* [Connecting to influxDB](https://github.com/boblemaire/IoTaWatt/wiki/Connecting-to-influxdb) 
* [Connecting to Emoncms](https://github.com/boblemaire/IoTaWatt/wiki/Connecting-to-eMonCMS)
