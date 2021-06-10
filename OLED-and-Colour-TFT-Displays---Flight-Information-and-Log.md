*MAV2Passthru* (Mav2PT) supports several display types on ESP boards, and from V2.63.8 on the Teensy 3.x:
* SSD1306 0.96" 128 x 64 OLED display module [click here](https://www.banggood.com/0_96-Inch-4Pin-White-IIC-I2C-OLED-Display-Module-12864-LED-For-Arduino-p-958196.html?rmmds=myorder&cur_warehouse=CN)
* TTGO T-Display ST7789  1.14" 240x240 colour LCD display [click here](https://www.banggood.com/LILYGO-TTGO-T-Display-ESP32-CP2104-WiFi-bluetooth-Module-1_14-Inch-LCD-Development-Board-p-1522925.html?rmmds=search&cur_warehouse=CN)
* TTGO_T2 SSD1331 0.95" 96 x 96 TFT display [click here](https://www.banggood.com/LILYGO-TTGO-T2-ESP32-0_95-OLED-SD-Card-WiFi-bluetooth-Module-Development-Board-p-1270477.html?akmClientCountry=America&&cur_warehouse=CN&utm_source=google&utm_medium=cpc_ods&utm_campaign=arvin-led-sds-view-blf-content&utm_content=arvin&gclid=CjwKCAiAt9z-BRBCEiwA_bWv-HxmLDClRl4dNVNIgoW27N2NwVGfDxI4H7r6jwSMVfpVgdgOG4j-VhoCuskQAvD_BwE)
* ILI9341 from about 2.8" to about 4" colour SPI 240 x 320 pixels  [click here](https://www.banggood.com/3_2-Inch-ILI9341-TFT-LCD-Display-Module-Touch-Panel-Geekcreit-for-Arduino-products-that-work-with-official-Arduino-boards-p-918609.html?cur_warehouse=CN&rmmds=search)

The display modules receive data through the 2 wire I2C bus or 4 wire SPI (faster) driven displays. Some drivers emulate SPI in software and a screen refresh or graphics can be slow. Rather use hardware SPI where possible.

The T-Display and the T2 boards come with displays pre-installed and wired, but the other display types can usually be bought separately and added on. Google your display type for wiring, data interface and voltages. If you have an ESP32 board with a pre-installed display, look for the default I2C or SPI pins on the schematic diagram and configure the board variant in config.h accordingly.

The default pin setups for the respective board variants in Mav2PT have all been tested to work with their pre-installed or an add-on display.

*MAV2Passthru* displays the status log information in 21 characters x 8 scrolling lines, but other displays may configure slightly different character width and height.

From v2.61.4, **up/down scrolling** of the display is available. The ESP32s use touch pins, while the ESP8266 and Teensy must use conventional digital pins if they are available.

From V2.63.2 Mav2PT supports a **flight information page/HUD**, as well as the usual **log display**. A designated touch pin or digital pin will toggle the display between the two types of pages, or 15 seconds after the most recent log message the flight info page will display. The page-up or page-down buttons will also cause the log to display. The info page / hud code may be found around line 1869 in the Utilities tab if you would like to customise it.

Flight Information Page

![](https://i.imgur.com/JMal0Z1.jpg)

Heltec WiFi Kit 32 OLED 0.96 Inch Mono or Dual Colour

![](https://i.imgur.com/n0nZ8Ed.jpg)

LILYGO®_TTGO T-Display ESP32 Full Colour 1.14 Inch LCD

![](https://i.imgur.com/DtVyL8q.jpg)

From V2.63.5 Mav2PT supports the ILI9341 2.8" 320 x 240 colour display, and a basic HUD for flight information.

![](https://i.imgur.com/FBhTZ5T.jpg)

![](https://i.imgur.com/Y74a1Tj.jpg)

![](https://i.imgur.com/mky3jl2.jpg)