WiFi, Bluetooth and/or SD/TF card input or output may be selected for the ESP32 platform only

Before compile/flashing, be sure to select the desired options as:

// Choose one only of these Flight-Controller-side I/O channels 
// How does Mavlink telemetry enter the converter?
#define FC_Mavlink_IO  0    // Serial Port (default)         
//#define FC_Mavlink_IO  1    // BlueTooth Classic - ESP32 only
//#define FC_Mavlink_IO  2    // WiFi - ESP32 only
//#define FC_Mavlink_IO  3    // SD Card / TF - ESP32 only


// Choose one only of these GCS-side I/O channels
// How does Mavlink telemetry leave the converter?
// These are optional, and in addition to the S.Port telemetry output
//#define GCS_Mavlink_IO  9    // NONE (default)
//#define GCS_Mavlink_IO  0    // Serial Port        
//#define GCS_Mavlink_IO  1    // BlueTooth Classic - ESP32 only
//#define GCS_Mavlink_IO  2    // WiFi - ESP32 only

//#define GCS_Mavlink_SD      // SD Card  - for ESP32 only

// Choose one - for ESP32 only
#define WiFi_Protocol 1    // TCP/IP
//#define WiFi_Protocol 2    // UDP     - not supported in AP mode - use for WiFiBroadcast

// Choose one - AP means advertise as an access point (hotspot). STA means connect to a known host
//#define WiFi_Mode   1  //AP            - not allowed for UDP protocol
#define WiFi_Mode   2  // STA
