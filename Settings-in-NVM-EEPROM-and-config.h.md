When a **new board** is booted for the **first time** after flashing the firmware, parameters and other settings configured by the user in config.h are saved into the non-volatile-memory (NVM / EEPROM) of the Mav2PT translator, and **persist after rebooting**.

Board variants without WiFi capability, like the Teensy 3.2 or RP2040, simply use the default settings defined in config.h

Board variants with **WiFi capability**, like those with ESP32 or ESP8266 MCUs, support a **web interface**. The web interface allows for the real-time management and change of general settings in non-volatile memory. Any changes take effect immediately (after an automatic reboot) on close of the web interface. Again, the settings persist after being changed. **Changes made to settings in config.h, even after compiling and re-flashing, will not reflect in non-volatile memory of previously used boards with web support enabled! The existing NVM settings will prevail.**

From v2.27.02 a **web enabled board with previously stored settings** can **reset the NVM to match the config.h** settings **by holding the pin designated resetEepromPin HIGH for 10 seconds**. After boot and during normal operation of the board, simply touch a wire jumper from the designated pin onto the 3.3v pin and watch the serial monitor log, or display log, for a confirmation message. You may want to use a 5k - 10k series resistor for safety reasons, but it is not strictly necessary if you are careful. The resetEepromPin is defined for your board variant in config.h. (Do not jumper the resetEepromPin permanently high, or the NVM will be reset every 10 seconds).

**A NVM setting refresh may be necessary after a major firmware upgrade, where settings have been added or removed**.

Another, but somewhat tedious, alternative is to temporarily enable the following setting, near the top of config.h:

#define Reset_EEPROM   // Reset EEPROM settings to config.h 

Compile, flash and run to reset the NVM, then deactivate (comment out) the setting, compile, and flash again, otherwise the EEPROM settings will be re-written on every boot and cause unnecessary ageing of the EEPROM.



