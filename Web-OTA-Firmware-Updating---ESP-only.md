The ESP32 and ESP8266 boards support web-based Over-The_Air firmware updating as an option, activated by default.

`#define WebOTA              // ESP only. Enable wifi web Over_The_Air firmware updating. Browse to IP.`

IMPORTANT NOTE: Default settings, like WiFi password, mode and protocol are read into non-volatile memory
the first time the ESP is booted after the first flash. Thereafter, changing many #define setting WILL HAVE NO EFFECT
because the settings in EEPROM will prevail. If these settings are corrupted and you are locked out of WiFi, 
un-comment this macro, compile and reflash:

#define Reset_Web_Defaults            // Reset settings in eeprom. Do this if eeprom settings are corrupt.
Do this one time, comment out again, and reflash or the #define defaults will continue to prevail !!

Once the ESP is up and running, either in STA mode, or AP mode, simply browse to the IP like this

`http://192.168.x.x`

The host IP is displayed on the OLED and the monitor log.

You will be presented with a login screen. 

![](https://i.imgur.com/IwSqckw.png)

Enter the username "admin", and password "changeme!". The password may be changed here in the code:

`char *otaPw                 = "changeme!";  // OTA password - change me!`


If your credentials are entered correctly, the updater screen appears

![](https://i.imgur.com/6FrrNWl.jpg)

Now browse to the binary you wish to flash, 

![](https://i.imgur.com/DgqC518.jpg)

and click Update

![](https://i.imgur.com/1hefZ5T.jpg)

Upon reaching 100%, the host ESP will reboot and run the new firmware.


