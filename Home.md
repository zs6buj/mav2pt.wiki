Welcome to the MavlinkToPassthru wiki


  BETA v0.24
 
    This program is free software. You may redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation. See here <http://www.gnu.org/licenses>

    The application was written in the hope that it will be useful, but it comes
    without any warranty or implied warranty of merchantability or fitness 
    for a particular purpose 
    
    *****************************************************************************

    Inspired by original S.Port firmware by Rolf Blomgren

    Written from scratch by Eric Stockenstrom - April/May 2018

    Acknowledgements and thanks to Craft and Theory (http://www.craftandtheoryllc.com/) for
    the Mavlink / Frsky Passthrough protocol

    Thank you to yaapu for advice on working with his excellent LUA scrip

    Thank you florent for advice on working with my FlightDeck

    *****************************************************************************

    Whereas the Orange (and some other) UHF Long Range RC and telemetry radio systems deliver 
    19.2kb/s two-way Mavlink link, the FrSky Taranis and Horus hand-held RC controllers expect
    to receive FrSky S.Port protocol telemetry for display on their screen.  While excellent 
    firmware is available to convert Mavlink to the native S.Port protocol, the author is 
    unaware of a suitable solution to convert to the Passthrough protocol. 

    Recently some excellent Lua scripts for Taris displays, like this one by yaapu 
    https://github.com/yaapu/FrskyTelemetryScript 
    
    This firmware converts APM or PX4 Mavlink telemetry to FrSky SPort passthrough telemetry, 
    and is designed to run on a Teensy 3.2, or cheap STM32F103 (with some small mods and a 
    signal inverter). The Mavlink procol telemetry can still be fed on to Mission Planner or 
    other GCSs.

    For now the Teensy 3.2 is prefered to the STM32 because of it's small size. It fits snugly 
    into the Orange LRS UHF RX/TX enclosure in the back bay of the Taranis, and requires no 
    external inverter.
    
    Originally written for use with ULRS UHF, which delivers Mavlink to the back bay of the 
    Taranis X9D Plus to provide Frsky Passthrough compatible telemety to yaapu's outstanding 
    LUA script.
    
    It could possibly also convert Mavlink from Pixhawk/PX4 Pro for display on the Taranis. 
    Work in progress.

    Select the target mpu by un-commenting either //#define Target_Teensy3x 
    or //#define Target_STM32

    Connections to Teensy3.2 are:

    1) SPort S --> TX1 Pin 1    Serial1) or Pin 8 (Serial3) - see #define frSerial below
    2) Mavlink <-- RX2 Pin 9
    3) Mavlink --> TX2Pin 10    Needed only for Parameter_Request_Read to get battery capacity 
                                parameters from Mavlink, or if data streams must be enabled 
                                (when SR0 paramter not set in APM). 
                                When in doubt, connect it
    4) Vcc 3.3V !
    5) GND

Change log:
v0.18   2018-05-09  Establish "home" position when we get 3D+ fix (fixtype 4) rather than after
                    5 seconds of fixtype 3
v0.19   2018-05-12  Now works with FlightDeck. Changed 0x5007 param from once at start, to 0.2 Hz
v0.20   2018-05-13  Tidy up
v0.21   2018-05-15  Add byte-stuffing on outgoing frsky payload - thanks Alex
v0.22   2018-05-15  Make txsw_pin (6) HIGH after battery parameters safely read shortly after 
                    start - for CMOS switch
v0.23   2018-05-16  Include crc in byte-stuffing. Modify data stream request code slightly.
v0.24   2018-05-16  Single source code targets Teensy 3.x or STM32F103C depending on #defines



