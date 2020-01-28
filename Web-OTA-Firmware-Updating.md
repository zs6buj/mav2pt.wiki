The ESP32 and ESP8266 boards support web-based Over-The_Air firmware updating as an option, activated by default.

`#define WebOTA              // ESP only. Enable wifi web Over_The_Air firmware updating. Browse to IP.`

Once the ESP is up and running, either in STA mode, or AP mode, simply browse to the IP like this

`http://192.168.x.x`

The host IP is displayed on the OLED and the monitor log.

You will be presented with a login screen. 

![](https://i.imgur.com/IwSqckw.png)

Enter the username "admin", and password "mav2pt". The password may be changed here in the code:

`char *otaPw                 = "mav2pt";  // OTA password - change me!`


If your credentials are entered correctly, the updater screen appears

![](https://i.imgur.com/6FrrNWl.jpg)

Now browse to the binary you wish to flash, 

![](https://i.imgur.com/DgqC518.jpg)

and click Update

![](https://i.imgur.com/1hefZ5T.jpg)

Upon reaching 100%, the host ESP will reboot and run the new firmware.


