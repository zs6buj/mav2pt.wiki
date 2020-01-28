The ESP32 and ESP8266 boards support web-based Over-The_Air firmware updating as an option, activated by default.

`#define WebOTA              // ESP only. Enable wifi web Over_The_Air firmware updating. Browse to IP.`

Once the ESP is up and running, either in STA mode, or AP mode, simply browse to the IP like this

`http://192.168.x.x`

The host IP is displayed on the OLED and the monitor log.

![]([img]https://i.imgur.com/IwSqckw.png[/img])

You will be presented with a login screen. Enter the username "Admin", and password "mav2pt"