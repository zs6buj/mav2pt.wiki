The LUA scripts from yaapu and Craft and Theory (FlightDeck), running on a Taranis or similar TX, expect to receive a regular telemetry frame reporting adequate RSSI (rf signal strength). In the absence of such a frame, the Taranis reports "Telemetry Lost".

This converter receives the RSSI information from the Flight Computer via Mavlink telemetry, and creates a Frsky sensor frame type 0xF101 for the Taranis and LUA script to interpret. This must be done at a frequency less than 1Hz to be effective.

Mav2Passthru supports three popular methods of determining RSSI

1. Receiver protocol - the RSSI is embedded in the FrSky sensor telemetry - default.
2. A designated RC PWM channel. ULRS, QLRS and some other long-range telemetry systems use a configuration tool to 
   designate an unused RC channel that carries the RSSI value.
3.  SiK telemetry modems, and long-range systems like RFD900x that use the SiK firmware, inject a special RSSI record into 
   the Mavlink telemetry carried by the system.

Before compiling and flashing Mav2Passthru, select the RSSI source by un-commenting the applicable line of code

`//#define RSSI_Source         0         // default FrSky receiver or ULRS (firmware emulates embedded rssi)

`//#define RSSI_Source         1         // Designated RC PWM channel - QLRS, Dragonlink ....

`#define RSSI_Source         2         // frame #109 injected by SiK radio firmware into Mavlink stream - `

`//#define RSSI_Source         3         // Dummy RSSI - fixed at 70% - use for debugging only`

Note that in Relay_Mode, two RSSI instances are reported:
1. The RSSI of the received signal at the aircraft - instance 28
2. The RSSI of the Taranis/Horus signal received at the relaying FrSky receiver (say XSR) - instance 25

Normally you would want 1. above to be reported on your transmitter screen, and not be particularly interested in 2.
Delete all sensors on your Taranis/Horus, then discover new sensors. Be sure to un-tick "Ignore Instances". Two instances, as per 1. and 2. should be discovered for RSSI. Use OpenTX to delete instance 25.

Finally, **be sure to define the RSSI parameters in Ardupilot** (via Mission Planner) correctly.
1. Connect the Mission Planner
2. Open the CONFIG/TUNING tab
3. Click on Full Parameter Tree
4. Navigate to RSSI, and expand the tree
5. Examine RSSI_Type, and enter the type that applies to your system
6. Enter the RSSI-CHANNEL if appropriate
7. Click Write Params

