The LUA scripts from yaapu and Craft and Theory (FlightDeck), running on a Taranis or similar TX, expect to receive a regular telemetry frame reporting adequate RSSI (rf signal strength). In the absence of such a frame, the Taranis reports "Telemetry Lost".

This converter receives the RSSI information from the Flight Computer via a Mavlink record type #65 (MAVLINK_MSG_ID_RC_CHANNELS), and creates a Frsky sensor frame type 0xF101 for the Taranis and LUA script to interpret.

On ULRS systems, for example, you can set up RSSI to be encoded on PWM channel 16 or an unused channel of your choice.  Ardupilot will then report this RSSI through record type #65 to the Taranis, and onward to the LUA script.

Note that in Relay_Mode, two RSSI instances are reported:
1. The RSSI of the received signal at the aircraft - instance 28
2. The RSSI of the Taranis/Horus signal received at the relaying FrSky receiver (say XSR) - instance 25

Normally you would want 1. above to be reported on your transmitter screen, and not be particularly interested in 2.
Delete all sensors on your Taranis/Horus, then discover new sensors. Be sure to un-tick "Ignore Instances". Two instances, as per 1. and 2. should be discovered for RSSI. Use OpenTX to delete instance 25.