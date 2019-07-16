   MavToPassthru 
 
    This application is free software. You may redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation. See here <http://www.gnu.org/licenses>

    The application was written in the hope that it will be useful, but it comes
    without any warranty or implied warranty of merchantability or fitness 
    for a particular purpose 
    
    *****************************************************************************

    Inspired by original S.Port firmware by Rolf Blomgren

    Author: Eric Stockenstrom

    Acknowledgements and thanks to Craft and Theory (http://www.craftandtheoryllc.com/) for
    the Mavlink / Frsky Passthru protocol

    Thank you to yaapu for advice and testing, and his excellent LUA script

    Thank you athertop for advice and testing
    
    Thank you florent for advice on working with FlightDeck

    *****************************************************************************
    
    While the DragonLink and Orange UHF Long Range RC and telemetry radio systems deliver 
    two-way Mavlink link, the FrSky Taranis and Horus hand-held RC controllers expect
    to receive FrSky S.Port protocol telemetry for display on their screen.  While excellent 
    firmware is available to convert Mavlink to the native S.Port protocol, the author is 
    unaware of a suitable solution to convert to the Passthru protocol. 

    Recently some excellent Lua scripts for Taranis displays, like this one by yaapu 
    https://github.com/yaapu/FrskyTelemetryScript 
    
    This firmware converts APM or PX4 Mavlink telemetry to FrSky SPort passthru telemetry, 
    and is designed to run on an ESP32,  Teensy 3.2, or cheap STM32F103 board (with a signal 
    inverter). The ESP32 implementation supports Bluetooth, WiFI and SD card I/O into and out
    of the converter, so for example, Mavlink telemetry can be fed directly into Mission
    Planner or QGround Control.

    The performance of the converter on the ESP32 platform is superior to that of the other boards.
    However, the Teensy is much smaller and fits neatly into the back bay of a Taranis or Horus
    transmitter. The STM32F103C boards are the more affordable, but require external inverters/
    converters for single wire S.Port connection.

    The PLUS version adds additional sensor IDs to Mavlink Passthru protocol DIY range

    FrSky telemetry is unlike regular telemetry. It evolved from a simple system to poll sensors 
    on a 'plane, and as the number of sensors grew over time so too did the telemetry requirements.
    Synchronous sensor polling is central to the telemetry, and timing is critical.

    On the other hand, most flight control computers manage internal and external sensors so 
    that the polling is handled internally. Telemetry is organised into meaningful records or 
    frames and sent asynchronously (whenever you like).

    The firmware was originally written for use with ULRS UHF, which delivers Mavlink to the 
    back bay of the Taranis X9D Plus to provide Frsky Passthru compatible telemetry to yaapu's 
    outstanding LUA script.

    The converter can work in one of three modes: Ground_Mode, Air_Mode or Relay_Mode

    Ground_Mode
    In ground mode, it is located in the back of the Taranis/Horus. Since there is no FrSky receiver
    to provide sensor polling, a routine in the firmware emulates FrSky receiver sensor polling. (It
    pretends to be a receiver for polling purposes). 
   
    Un-comment this line       #define Ground_Mode      like this.

    Air_Mode
    In air mode, it is located on the aircraft between the FC and a Frsky receiver. It converts 
    Mavlink out of a Pixhawk and feeds passthru telemetry to the frsky receiver, which sends it 
    to the Taranis on the ground. In this situation it responds to the FrSky receiver's sensor 
    polling. The APM firmware can deliver passthru telemetry directly without this converter, but as 
    of July 2019 the PX4 Pro firmware cannot, and therefor requires the converter. 
   
    Un-comment this line      #define Air_Mode    like this
   
    Relay_Mode
    Consider the situation where an air-side LRS UHF tranceiver (trx) (like the DragonLink or Orange), 
    communicates with a matching ground-side UHF trx located in a "relay" box using Mavlink 
    telemetry. The UHF trx in the relay box feeds Mavlink telemtry into our passthru converter, and 
    the converter feeds FrSky passthru telemtry into the FrSky receiver (like an XSR), also 
    located in the relay box. The XSR receiver (actually a tranceiver - trx) then communicates on 
    the public 2.4GHz band with the Taranis on the ground. In this situation the converter need not 
    emulate sensor polling, as the FrSky receiver will provide it. However, the converter must 
    determine the true rssi of the air link and forward it, as the rssi forwarded by the FrSky 
    receiver in the relay box will incorrectly be that of the short terrestrial link from the relay
    box to the Taranis.  To enable Relay_Mode :
    Un-comment this line      #define Relay_Mode    like this

    From version 2.12 the target board/platform is selected automatically

    Battery capacities in mAh can be 
   
    1 Requested from the flight controller via Mavlink
    2 Defined within this firmware  or 
    3 Defined within the LUA script on the Taranis/Horus. This is the prefered method.
     
      *The dreaded "Telemetry Lost" enunciation!*

    The popular LUA telemetry scripts use RSSI to determine that a telemetry connection has been successfully established 
    between the 'craft and the Taranis/Horus. Be sure to set-up RSSI properly before testing the system, or un-comment  
    #define Frs_Dummy_rssi temporarily while testing.
