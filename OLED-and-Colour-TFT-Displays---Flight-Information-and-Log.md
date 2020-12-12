The ESP versions of *MAV2Passthru* (Mav2PT) support either a 0.96" OLED display module [click here](https://www.banggood.com/0_96-Inch-4Pin-White-IIC-I2C-OLED-Display-Module-12864-LED-For-Arduino-p-958196.html?rmmds=myorder&cur_warehouse=CN), or a 1.14 Inch colour LCD display [click here](https://www.banggood.com/LILYGO-TTGO-T-Display-ESP32-CP2104-WiFi-bluetooth-Module-1_14-Inch-LCD-Development-Board-p-1522925.html?rmmds=search&cur_warehouse=CN). These display module receive data through the 2 wire I2C bus, as opposed to some alternative ESP32 boards which already have 4 pin SPI driven displays. Either type should work, but some changes to the Adafruit_SSD1306 library would be required.

The SDA and SCL pins are wired to the ESP32 boards default I2C pins, plus VCC (3.3V) and GND. If you have a different ESP32 board, look for the default I2C pins on the schematic diagram and configure the board variant in config.h accordingly.

Using the Adafruit_SSD1306 library, *MAV2Passthru* displays general status information in 21 characters x 8 scrolling lines, but other configurations are possible.

From v2.61.4, **up/down scrolling** of the display is available. The ESP32s use touch pins, while the ESP8266s must use conventional digital pins if they are available.

From V2.63.2 Mav2PT supports a **flight information page**, as well as the usual **log display**. A designated touch pin or digital pin will toggle the display between the two types of pages, or 30 seconds after the most recent log  message the flight info page will display, until another touch of the toggle button. The info page code may be found around line 1110 in the Utilities tab if you would like to customise.

Flight Information Page

![](https://i.imgur.com/JMal0Z1.jpg)

Heltec WiFi Kit 32 OLED 0.96 Inch Mono or Dual Colour

![](https://i.imgur.com/n0nZ8Ed.jpg)

LILYGO®_TTGO T-Display ESP32 Full Colour 1.14 Inch LCD

![](https://i.imgur.com/DtVyL8q.jpg)

From V2.63.5 Mav2PT supports the ILI9341 2.8" 320 x 240 colour display, and a basic HUD for flight information. More work needs to be done here.

![](https://i.imgur.com/Y74a1Tj.jpg)

![](https://i.imgur.com/mky3jl2.jpg)