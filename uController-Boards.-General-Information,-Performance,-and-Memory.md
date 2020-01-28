### Espressif ESP32_D (Dual Core)

The board used for this project is described as "Official DOIT ESP32 Development Board" and has 30 pins.  See [here](https://www.aliexpress.com/item/32836550008.html?algo_pvid=c3b7fe96-5724-46e6-ace4-5ad35237799f&algo_expid=c3b7fe96-5724-46e6-ace4-5ad35237799f-5&btsid=37713875-22b2-4100-bbc2-b37ed03f6f17&ws_ab_test=searchweb0_0,searchweb201602_9,searchweb201603_53). I have seen variants with the same or similar descriptions advertised on-line, with widely differing prices and quality. Pin counts varying from 28 to 38 as the board maker may choose to exposed more or fewer pins of the embedded SOC. Remarkably all the ones I have bought have worked. Physical pin markings vary according to the whims of the board makers, but the numbering generally relates back to the Espressif SOC's GPIO numbers.

Processors:
* CPU: Xtensa dual-core (or single-core) 32-bit LX6 microprocessor, operating at 160 or 240 MHz and performing at up to 600 DMIPS
* Ultra low power (ULP) co-processor

Memory: 
* 4 MB Flash
* 520 KB SRAM
* EEPROM emulated in Flash

Typical build summary after flashing _Mav2Passthru_ 

![ESP32-D](https://i.imgur.com/2Db5IK5.jpg)

### Espressif ESP8266

Memory:
32 KiB instruction RAM
32 KiB instruction cache RAM
80 KiB user-data RAM
16 KiB ETS system-data RAM
 
Processor: L106 32-bit RISC microprocessor core based on the Tensilica Xtensa Diamond Standard 106Micro 
running at 80 MHz or 160 MHz

External QSPI flash: up to 16 MiB is supported (512 KiB to 4 MiB typically included)

UART on dedicated pins, plus a transmit-only UART can be enabled on GPIO2

Typical build summary after flashing _Mav2Passthru_ 

`Sketch uses 359144 bytes (34%) of program storage space. Maximum is 1044464 bytes.`
`Global variables use 46228 bytes (56%) of dynamic memory, leaving 35692 bytes for local variables. Maximum is 81920 bytes.`
### Teensy 3.2
Processor:
* CPU: Single ARM®Cortex®-M4 microprocessor, operating at 72 MHz, over-clockable to 96 MHz

Memory: 
* 256 KB Flash
* 64 KB SRAM
* 2048 EEPROM

Typical build summary after flashing _Mav2Passthru_ 

![Teensy 3.2](https://i.imgur.com/02jGikI.jpg)

### STM32F103xx Blue Pill
Processor:
* CPU: Single ARM®Cortex®-M3 microprocessor, operating at 72 MHz, over-clockable to 128 MHz

Memory: 
* 128 KB Flash
* 20 KB SRAM
* EEPROM emulated in Flash

Typical build summary after flashing _Mav2Passthru_ 

![BluePill](https://i.imgur.com/8MjnI8M.jpg)

### STM32F103xx Maple Mini (Original bootloader)
Processor:
* CPU: Single ARM®Cortex®-M3 microprocessor, operating at 72 MHz, over-clockable to 128 MHz

Memory: 
* 108 KB Flash 
* 17 KB SRAM 
* EEPROM emulated in Flash

Typical build summary after flashing _Mav2Passthru_ 

![](https://i.imgur.com/IRZNxby.jpg)

Despite the low amount of dynamic ram available, the board has generally performed adequately up to now. Be aware that if  memory demands increase due to further development of _Mav2Passthru_ the situation might change