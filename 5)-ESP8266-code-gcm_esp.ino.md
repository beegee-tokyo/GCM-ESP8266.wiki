#### gcm_esp.ino

This file contains the necessary includes, global variables and functions for the GCM functions. <span style="color: #ff0000;">**THIS IS THE PART YOU WANT TO INCLUDE INTO YOUR OWN CODE TO USE THE GCM FUNCTIONALITY!**</span>

_**Includes:**_
```
#include <ESP8266WiFi.h>    // Needed for the client connection to the GCM server
#include <ArduinoJson.h>    // Needed to handle the JSON objects (see page 2 how to install it)
#include <FS.h>             // Needed to save/read/delete the Android registration IDs in a file
#include "gcmInfo.h"        // Holds the API key
```

_**Defines:**_
```
>#define DEBUG_OUT          // Enable to send debug information over serial connection
#define MAX_DEVICE_NUM 5   // Maximum number of Android devices that can register to the push messages
```

For the testing I limited the maximum number of Android devices that can be served to 5. Of course this value can be changed to your personal needs. 

_**Global variables:**_
```
/** Google Cloud Messaging server address */
char serverName[] = "http://android.googleapis.com";
/** Google Cloud Messaging host */
String hostName = "android.googleapis.com";
/** WiFiClient class to communicate with GCM server */
WiFiClient gcmClient;
/** Reason of failure of received command */
String failReason = "unknown";

/** Array to hold the registered Android device IDs (max 5 devices, extend if needed)*/
String regAndroidIds[MAX_DEVICE_NUM];
/** Number of registered devices */
byte regDevNum = 0;
```

serverName[] and hostName only differ in the additional "http://". But saving it as a char array and as a string makes it easier to handle in the function _gcmSendMsg()_. 

The array regAndroidIds holds the Android registration IDs. Here the IDs are stored as Strings for easy use in the function _gcmSendMsg()_. As the registration IDs have a fixed length of 140 characters this could be as well defined as an array of character arrays. 

The byte regDevNum holds the number of currently registered devices.

_**The functions:**_<br />
**boolean gcmSendMsg()**<br />
gcmSendMsg accepts either one or two arguments.
If two arguments are given the first one is a Json array with the keys (aka names of the messages), second one is a Json array with the messages itself. I chose to use Json arrays here to make it possible to have mixed type messages. e.g. some messages can be string, others be integer or float. Possible message formats:
```
boolean, float, double, signed char, signed long, signed int, signed short, unsigned char, unsigned long, unsigned int, unsigned short, const char *, const String &
```

The following example would send a push notification with three messages the "power" (as a float), "light" (as an integer) and "status" (as a string) to the registered Android devices:
```
// Create messages and keys as JSON arrays
DynamicJsonBuffer jsonBufferKeys;
DynamicJsonBuffer jsonBufferMsgs;
JsonArray& msgKeysJSON = jsonBufferKeys.createArray();
JsonArray& msgsJSON = jsonBufferMsgs.createArray();

msgKeysJSON.add("power");
msgKeysJSON.add("light");
msgKeysJSON.add("status");
msgsJSON.add(720.45);
msgsJSON.add(7391);
msgsJSON.add("Solar panel active");
gcmSendMsg(msgKeysJSON, msgsJSON);
```
gcmSendMsg will send the push notification to all registered devices!

gcmSendMsg can be used as well with only one argument which must be a correct formatted Json object which is directly used to build up the request to the GCM server.

The first signature of the function:

First step in the function is to update the list with the registered devices and do some basic checks.
```
boolean gcmSendMsg(JsonArray& pushMessageIds, JsonArray& pushMessages) {
  // Update list of registered devices
  getRegisteredDevices();

  if (regDevNum == 0) { // Any devices already registered?
    failReason = "No registered devices";
    return false;
  }

  if (pushMessageIds.size() != pushMessages.size()) {
    failReason = "Different number of keys and messages";
    return false;
  }

  int numData = pushMessageIds.size();
  String data;
```
Next we build up the Json object that needs to be sent to the GCM server. Inside the Json object is one Json array which holds the IDs we want the message to be sent to, the message itself is hold within another Json object that can contain The format is:
```
{"registration_ids":["--ID1--","--ID2--",...],"data":{"--KEY1--":"--VALUE1--","--KEY2--":"--VALUE2--",...}}
```
The two key "registration_ids" and "data" are mandatory, the ids must be valid 140 character strings, the key-value pairs must be string:value, where value can be any type as listed above. It is task of the Android app that receives the push notification to parse this key-value pairs.
```
  // Create JSON object with registration_ids and data
  if (numData != 0) {
    DynamicJsonBuffer jsonBuffer;
    DynamicJsonBuffer jsonDataBuffer;

    // Prepare JSON object
    JsonObject& msgJSON = jsonBuffer.createObject();
    // Add registration ids to JsonArray regIdArray in the JsonObject msgJSON
    JsonArray& regIdArray = msgJSON.createNestedArray("registration_ids");
    for (int i=0; i<regDevNum; i++) {
      regIdArray.add(regAndroidIds[i]);
    }
    // Add message keys and messages to JsonObject dataArray
    JsonObject& dataArray = jsonDataBuffer.createObject();
    for (int i=0; i<numData; i++) {
      String keyStr = pushMessageIds.get(i);
      dataArray[keyStr] = pushMessages.get(i);
    }
    // Add JsonObject dataArray to JsonObject msgJSON
    msgJSON["data"] = dataArray;
    msgJSON.printTo(data);
  } else { // No data to send
    failReason = "No data to send";
    return false;
  }
```
After the Json object with the registration IDs and the data is built successfully gcmSendOut is called to connect to the GCM server and post the push notification request:
```
  return gcmSendOut(data);
}
```

The second signature of the function:

First step in the function is to update the list with the registered devices and do some basic checks.
```
boolean gcmSendMsg(JsonObject& pushMessages) {
  // Update list of registered devices
  getRegisteredDevices();

  if (regDevNum == 0) { // Any devices already registered?
    failReason = "No registered devices";
    return false;
  }
	
  String data;
```
Next we build up the Json object that needs to be sent to the GCM server. Inside the Json object is one Json array which holds the IDs we want the message to be sent to, the message itself is hold within another Json object that can contain The format is:
```
{"registration_ids":["--ID1--","--ID2--",...],"data":{"--KEY1--":"--VALUE1--","--KEY2--":"--VALUE2--",...}}
```
The two key "registration_ids" and "data" are mandatory, the ids must be valid 140 character strings, the key-value pairs must be string:value, where value can be any type as listed above. It is task of the Android app that receives the push notification to parse this key-value pairs.
```
  // Create JSON object with registration_ids and data
  DynamicJsonBuffer jsonBuffer;
  DynamicJsonBuffer jsonDataBuffer;

  // Prepare JSON object
  JsonObject& msgJSON = jsonBuffer.createObject();
  // Add registration ids to JsonArray regIdArray in the JsonObject msgJSON
  JsonArray& regIdArray = msgJSON.createNestedArray("registration_ids");
  for (int i=0; i<regDevNum; i++) {
    regIdArray.add(regAndroidIds[i]);
  }
  // Add JsonObject pushMessages to JsonObject msgJSON
  msgJSON["data"] = pushMessages;
  msgJSON.printTo(data);
```
After the Json object with the registration IDs and the data is built successfully gcmSendOut is called to connect to the GCM server and post the push notification request:
```
  return gcmSendOut(data);
}
```

**boolean writeRegIds()**<br />
This function is writing the content of the array with the registration IDs to the file gcm.txt in the file system of the ESP8266. The registration IDs are written as a Json formatted string to the text file. First we try to open the file for writing
```
boolean writeRegIds() {
  // Open config file for writing.
  File devicesFile = SPIFFS.open("/gcm.txt", "w");
  if (!devicesFile) {
    failReason = "Failed to open gcm.txt for writing";
    return false;
  }
```
Then we prepare the Json object for the registration IDs and add the content of the regAndroidIds array to the Json object
```
  // Create new device ids as JSON
  DynamicJsonBuffer jsonBuffer;

  // Prepare JSON object
  JsonObject& regIdJSON = jsonBuffer.createObject();

  // Add existing devices to JSON object (if any)
  for (int i=0; i<regDevNum; i++) {
    regIdJSON[String(i)] = regAndroidIds[i];
  }
```
Before writing to the file we convert the Json object into a string
```
  // Convert JSON object to String
  String jsonTxt;
  regIdJSON.printTo(jsonTxt);

  // Save status to file
  devicesFile.println(jsonTxt);
  devicesFile.close();
  return true;
}
```

**boolean getRegisteredDevices()**<br />
This function reads the IDs from the file gcm.txt and stores them into the global variables regAndroidIds[]. The number of IDs is stored in regDevNum. First step is to open the file for reading
```
boolean getRegisteredDevices() {
  // First get registered devices from the files
  // open file for reading.
  File devicesFile = SPIFFS.open("/gcm.txt", "r");
```
If successful we read the content into a string and parse it to a Json object
```
  if (devicesFile) // Found file
  {
    // Read content from config file.
    String content = devicesFile.readString();
    devicesFile.close();

    // Convert file content into JSON object
    DynamicJsonBuffer jsonBuffer;
    JsonObject& regIdJSON = jsonBuffer.parseObject(content);
```
If the parsing was successful the elements of the Json object are stored in the variable regAndroidIds[]
```
    if (regIdJSON.success()) // Found some entries
    {
      regDevNum = 0;
      for (int i=0; i<MAX_DEVICE_NUM; i++) {
        if (regIdJSON.containsKey(String(i))) { // Found an entry
          regAndroidIds[i] = regIdJSON[String(i)].asString();
          regDevNum++;
        }
      }
      return true;
```
And some error handling at the end of the function
```
  } else { // File content is not a JSON string
      failReason = "File content is not a JSON string";
      return false;
    }
  } else { // File not found
    failReason = "File does not exist";
    return false;
  }
}
```

**boolean addRegisteredDevice()**<br /> 
This function adds a new ID to the array regAndroidIds and then calls writeRegIds to save them in the file system. In the example I limited the number of devices to 5, but with 1Mb storage in the file system a much higher number of registered devices could be handled. First three checks are done
*   check if the ID has the correct length
*   available space to store the ID
*   ID is not yet registered
```
boolean addRegisteredDevice(String newDeviceID) {
  // Basic check if newDeviceID is valid
  if (newDeviceID.length() != 140) {
    failReason = "Invalid device id";
    return false;
  }
  // First get registered devices from the files
  if (!getRegisteredDevices) {
    return false;
  }

  // Number of devices < MAX_DEVICE_NUM ???
  if (regDevNum == MAX_DEVICE_NUM) {
    failReason = "Maximum number of devices registered";
    return false;
  }

  // Check if id is already in the list
  for (int i=0; i<regDevNum; i++) {
    if (regAndroidIds[i] == newDeviceID) {
      failReason = "Devices already registered";
      return false;
    }
  }
```
If all checks are ok we add the new ID to the array regAndroidIds and call writeRegIds to update the stored file
```
  // Add new ID to regAndroidIds[]
  regDevNum += 1;
  regAndroidIds[regDevNum-1] = newDeviceID;

  if (writeRegIds()) {
    // Refresh list with registered devices
    getRegisteredDevices();
    return true;
  } else {
    // Refresh list with registered devices
    getRegisteredDevices();
    return false;
  }
}
```

**boolean delRegisteredDevice()**<br /> 
This function can be found three times, but with different arguments. 
_delRegisteredDevice()_ deletes all stored registration IDs<br />
_delRegisterDevice(String delRegId)_ deletes only the ID given in the string delRegId<br />
_delRegisterDevice(int delRegIndex)_ deletes only the ID at the position (index) delRegIndex   


**boolean delRegisteredDevice()** 
First refresh the list of registered IDs
```
boolean delRegisteredDevice() {
  // First get registered devices from the files
  if (!getRegisteredDevices) {
    return false;
  }
```
Then we delete the file gcm.txt and set the number of registered devices to 0
```
  if (SPIFFS.remove("/gcm.txt")) {
    regDevNum = 0;
    return true;
  } else {
    failReason = "Error while deleting registration file";
    return false;
  }
  return false;
}
```

**boolean delRegisteredDevice(String delRegId)**<br />
First refresh the list of registered IDs
```
boolean delRegisteredDevice(String delRegId) {
  int delRegIndex;
  // First get registered devices from the files
  if (!getRegisteredDevices) {
    return false;
  }
```
Then we are searching the ID we want to delete in the regAndroidIds array
```
  // Search for id entry
  boolean foundIt = false;
  for (int i=0; i<regDevNum; i++) {
    if (regAndroidIds[i] == delRegId) {
      foundIt = true;
      delRegIndex = i;
      break;
    }
  }
```
If the ID was in the array we delete and fill the gap by shifting the other IDs towards the top of the array. Then we store the new list in the file system
```
  if (foundIt) {
    // delete id entry
    regAndroidIds[delRegIndex] = "";
    for (int i=delRegIndex; i<regDevNum-1; i++) {
      // Shift other ids 
      regAndroidIds[i] = regAndroidIds[i+1];
    }
    regDevNum -= 1;
    if (!writeRegIds()) {
      return false;
    } else {
      return true;
    }
```
And some error handling at the end
```
  } else {
    failReason = "Could not find registration id " + delRegId;
    return false;
  }
  return false;
}
```

**boolean delRegisteredDevice(int delRegIndex)**<br />
First refresh the list of registered IDs and make a
```
boolean delRegisteredDevice(int delRegIndex) {
  // First get registered devices from the files
  if (!getRegisteredDevices) {
    return false;
  }
```
Then we check if the index is within the limits, delete the entry at the index delRegIndex and fill the gap by shifting the other IDs towards the top of the array.  Then we store the new list in the file system
```
  // delete id entry
  String delRegId = regAndroidIds[delRegIndex];
  regAndroidIds[delRegIndex] = "";
  for (int i=delRegIndex; i<regDevNum-1; i++) {
    // Shift other ids 
    regAndroidIds[i] = regAndroidIds[i+1];
  }
  regDevNum -= 1;
  if (!writeRegIds()) {
    return false;
```
And some error handling at the end
```
  } else {
    return true;
  }
  return false;
}
```

**boolean gcmSendOut(String data)**<br />
gcmSendOut is used internally only by gcmSendMsg to send the prepared data to the GCM server<be />
First we stop eventually still running clients
```
boolean gcmSendOut(String data) {
  gcmClient.stop(); // Just to be sure
  String resultJSON; // For later use
```
Second we connect to the GCM server and send the POST header and body
```
  if (gcmClient.connect(serverName, 80)) {
    String postStr = "POST /gcm/send HTTP/1.1\r\n";
    postStr += "Host: " + hostName + "\r\n";
    postStr += "Accept: */";
    postStr += "*\r\n";
    postStr += "Authorization: key=" + API_key + "\r\n"; // Here the application specific API key is inserted
    postStr += "Content-Type: application/json\r\n";
    postStr += "Content-Length: ";
    postStr += String(data.length());
    postStr += "\r\n\r\n";
    postStr += data; // Here the Json object with the IDs and data is inserted
    postStr += "\r\n\r\n";
		
    gcmClient.println(postStr); // Here we send the complete POST request to the GCM server
```
Then we wait for the response from the GCM server to check if the request was accepted:
```
    // Get response from GCM server
    String inString = "";
    while (gcmClient.available()) 
    {
      char inChar = gcmClient.read();
      inString += (char)inChar;
    }
    if (inString.indexOf("200 OK") >= 0) {
      int startOfJSON = inString.indexOf("{\"multicast_id");
      int endOfJSON = inString.indexOf("}]}");
      resultJSON = inString.substring(startOfJSON,endOfJSON+3);
      failReason = resultJSON;
    } else {
      failReason = "Sending not successful";
    }
    gcmClient.stop();
  } else {
    failReason = "Connection to GCM server failed!";
  }
```
The result is somewhere hidden in the response. Best thing is to first check if the response contains "200 OK", because that means that the GCM server accepted our request. The detailed response from the GCM server is a Json object which looks like
```
{"multicast_id":5923791905605145654,"success":3,"failure":0,"canonical_ids":0,"results":[{"message_id":"0:1454298410810777%adf4b72ff9fd7ecd"},{"message_id":"0:1454298410810780%adf4b72ff9fd7ecd"},{"message_id":"0:1454298410810779%cbe2ca3ff9fd7ecd"}]}
```
Important here are the keys "success" and "failure". They tell us to how many Android devices the message was successfully transferred (or not!).

For now I do not parse this result in the code but I return it to the calling code as "failReason".

Some final householding:
```
  if (failReason != "success") {
    failReason = resultJSON;
    return false;
  } else {
    failReason = resultJSON;
    return true;
  }
}
```
