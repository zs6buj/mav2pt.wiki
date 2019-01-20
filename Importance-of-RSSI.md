The LUA scripts from yaapu and Craft and Theory (FlightDeck), running on a Taranis or similar TX, expect to receive a regular telemetry frame reporting adequate RSSI (rf signal strength). In the absence of such a frame, the Taranis reports "Telemetry Lost".

This converter receives the RSSI information from the Flight Computer via a Mavlink record type #65 (MAVLINK_MSG_ID_RC_CHANNELS), and creates a Frsky sensor frame type 0xF101 for the Taranis and LUA script to interpret.

On ULRS systems, for example, you can set up RSSI to be encoded on PWM channel 16 or an unused channel of your choice.  Ardupilot will then report this RSSI through record type #65 to the Taranis, and onward to the LUA script.