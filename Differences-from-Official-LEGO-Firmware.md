This page documents significant differences between `lms2012-compat` and the official LEGO firmware.

* Analog values are polled at 100Hz instead of 1000Hz. (This is done for technical reasons. At 1000Hz, it uses too much CPU and the EV3 becomes unusably slow.)
* Wired Ethernet works just like Wi-Fi. You can use a USB to wired Ethernet dongle to connect to the EV3-G software and it will appear as a Wi-Fi connection.