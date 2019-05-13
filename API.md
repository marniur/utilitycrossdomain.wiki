## Here is the list of relevant APIs:

* Hue Bridge: 100.100.149.221
* Bosch
  * [Bosch Things Service](https://things.eu-1.bosch-iot-suite.com/dokuwiki/doku.php?id=dev_guide:start)
  * [Bosch Things for BCX](http://connect.bosch-iot-suite.com/bc/x/devices)
* Bosch Grid Optimization Manager [DSI](http://217.110.190.86/DSI/apidocs/index.html); [TSM](http://217.110.190.86/TSM/apidocs/index.html)
  * Direct links to relevant DSI and TSM calls: [SET schedules](http://217.110.190.86/DSI/apidocs/resource_DeviceResource.html#resource_DeviceResource_setSchedule_PUT); [READ values](http://217.110.190.86/TSM/apidocs/resource_DataPointResource.html#resource_DataPointResource_getEntityValues_GET); [WRITE values](http://217.110.190.86/TSM/apidocs/resource_DataPointResource.html#resource_DataPointResource_insertEntityValues_PUT)
* EWE Congestion Simulation, via Grid Optimization Manager
* Devolo Gateway (TBD)
* [openHAB](https://www.openhab.org/)
  * Sites / Docs
    * [Official Documentation](https://www.openhab.org/docs/)
    * [Development Environment setup](https://www.openhab.org/docs/developer/)
    * [openHAB Flic Button Binding / Add-On Download & Docs](https://github.com/pfink/openhab2-flicbutton) (Flic Buttons available within the HW library in 1st floor)
    * [openHAB Philips Hue Binding](https://www.openhab.org/addons/bindings/hue/)
    * [openHAB Amazon Echo Control Binding](https://www.openhab.org/addons/bindings/amazonechocontrol/)
  * Devices / Endpoints within BCX developer network
    * openHAB BCX Demo Server (REST API): https://100.100.200.201:8443/
    * openHAB BCX Demo Server (REST API) - Hue REST Endpoint: E.g. https://100.100.200.201:8443/rest/items/CeilingLeft_Dimmer (fetches state. 1-99 -> On [dimming level]. 0 -> Off.)
* [Amazon Echo](https://developer.amazon.com/de/docs/ask-overviews/build-skills-with-the-alexa-skills-kit.html)
* [Here.com API](https://developer.here.com/documentation)
  * [Here.com Weather Forecasts](https://developer.here.com/documentation#weather)
* [B/S/H Home Connect (Fridge and coffee maker)](https://developer.home-connect.com/  )