Arduino based scale for weighing model aircraft. Relatively few components are required and should be easy to recreate, even for beginners in electronics. The most important functions:

* supports scales with 2 or 3 load cells
* supports ESP8266 (also Wifi Kit 8) and Arduino with ATmega328, ATmega32u4
* Automatic calibration based on a reference object, which means no laborious determination of calibration values
* Display via OLED display
* Battery voltage can be measured
* Settings are made via a menu via the serial interface
* With the ESP8266, settings can also be made easily via the web page
* Settings are permanently saved in the EEprom and do not have to be re-parameterized after a software update
* Only a few components required, which makes assembly quick and easy