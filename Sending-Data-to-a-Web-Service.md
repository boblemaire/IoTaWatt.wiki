As a standalone unit, IoTaWatt is a very capable data logger with an integrated web server/API interface that can provide real-time as well as historical data to any web connected client. That said, there are limitations in that queries can take several seconds and the web server currently works with locally connected clients on the same WiFi network and requires port forwarding and dynamic DNS to access from outside. There is also a chance that the local datalogs can be lost along with all of the accumulated history and there is no local backup capability yet.

There are cloud based services available that will store uploaded data logger information and present that data to client applications across the internet. IoTaWatt has the capability to upload its data to those servers while still maintaining all of its own local logging and reporting capabilities.

As of this writing, IotaWatt supports two such web based services: Emoncms and influxDB.  They are described in more detail on their respective pages that follow.  Additionally, support for reporting data to pvoutput is anticipated in the near future.  pvoutput is a global repository of PV sites with a comparative analysis tools and grouping capabilities.

IoTaWatt can support multiple upload services simultaneously, so it's not necessary to sacrifice uploading to an influxDB database in order to participate in the pvoutput project.

To initiate configuration of any web server, select the Setup Web Server tab and select a server you would like to use from the dropdown list. If you previously configured a web service and wish to discontinue reporting there, select it and then delete it.

[Connecting to Emoncms](https://github.com/boblemaire/IoTaWatt/wiki/Connecting-to-eMonCMS)
