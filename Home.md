Welcome to the MavlinkToPassthru wiki


  BETA v0.17
 
   
    Inspired by original S.Port firware by Rolf Blomgren

    Written from scratch by Eric Stockenstrom - April/May 2018

    Acknowledgements and thanks to Craft and Theory (http://www.craftandtheoryllc.com/) for
    the Mavlink / Frsky Passthrough protocol

    *****************************************************************************

    This firmware converts APM or PX4 Mavlink telemetry to FrSky SPort passthrough telemetry, 
    and is designed to run based on Teensy 3.2, or STM32 with some small mods and a signal 
    inverter.

    For now the Teensy 3.2 is prefered to the STM32 because of it's small size. It fits snugly 
    into the  Orange LRS UHF RX/TX enclosure in the back bay of the Taranis, and requires no 
    external inverter.
    
    Originally written for use with ULRS UHF, which delivers Mavlink to the back bay of the 
    Taranis X9D Plus to provide Frsky Passthrough compatible telemety to yaapu's outstanding 
    LUA script.
    
    It could possibly also be used to convert Mavlink from Pixhawk/PX4 Pro for display on the Taranis. 
    Not tested. 

    Connections to Teensy3.2 are:

    1) SPort S --> TX1 Pin 1    Serial1) or Pin 8 (Serial3) - see #define frSerial below
    2) Mavlink <-- RX2 Pin 9
    3) Mavlink --> TX2Pin 10    Needed only for Parameter_Request_Read to get battery capacity parameters from Mavlink, 
                                or if data streams must be enabled (when SR0 paramter not set in APM). 
                                When in doubt, connect it
    4) Vcc 3.3V !
    5) GND



