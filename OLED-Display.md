The ESP32 version of *MAV2Passthru* supports a 0.96" OLED display module [click here](https://www.banggood.com/0_96-Inch-4Pin-White-IIC-I2C-OLED-Display-Module-12864-LED-For-Arduino-p-958196.html?rmmds=myorder&cur_warehouse=CN). This particular display module receives data through the 2 wire I2C bus, as opposed to some alternative ESP32 boards which already have 4 pin SPI driven displays. Either type should work, but some changes to the Adafruit_SSD1306 library would be required.

The SDA and SCL pins are wired to the ESP32 Dev Board default I2C pins 21 and 22, plus VCC (3.3V) and GND. If you have a different ESP32 board, look for the default I2C pins on the schematic diagram.

Using the Adafruit_SSD1306 library, *MAV2Passthru* displays general status information in 21 characters x 8 scrolling lines like this



![](https://i.imgur.com/sTwxw4Q.jpg)