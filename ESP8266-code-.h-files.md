I splitted the ESP8266 code into 4 files

*   wifiAPinfo.h -> contains the name and login credentials for the local WiFi <span style="color: #ff0000;">_(not shared for privacy reasons)_</span>
*   gcmInfo.h -> contains the API key for the GCM <span style="color: #ff0000;">_(not shared for privacy reasons)_</span>
*   gcm_esp.ino -> functions for GCM and handling the registration IDs
*   gcm_esp_test.ino -> web server function, setup and main loop

####wifiAPinfo.h

This file contains the name and login credentials for my local WiFi and of course I am not sharing this information here. You have to create this file and enter your own WiFi informations:
```
/** SSID of local WiFi network */
const char* ssid = "===YOUR_AP_SSID_HERE===";
/** Password for local WiFi network */
const char* password = "===YOUR_WIFI_PASSWORD_HERE===";
```

#### gcmInfo.h

This file contains the API key given by Google Developer Console. Obviously I am not sharing this information here. You have to create this file and enter your own API key:
```
>/** Google API key */
const String API_key = "===YOUR_GOOGLE_API_KEY_HERE===";
```