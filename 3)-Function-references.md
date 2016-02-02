Beside of the webserver, only 5 functions are needed for the GCM functionality and handling of the registration ids:<br /><br />
**boolean gcmSendMsg()**

_Description_<br />
```
prepares the JSON object holding the registration IDs and data and calls gcmSendOut to forward the request to the GCM server
```

_Signatures_<br />
```
boolean gcmSendMsg(JsonArray& pushMessageIds[], JsonArray& pushMessages);
boolean gcmSendMsg(JsonObject& pushMessages);
```

_Arguments_<br />
```
pushMessageIds Json array with the key(s) for the message(s)
pushMessages Json array with the message(s) or Json object with key:message fields
```

_Used_ _global_ _variables_<br />
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```

_Return value_<br />
```true if the request was successful send to the GCM server
false if sending the request to the GCM server failed```

_Example_<br />
```
// Create messages and keys as JSON arrays
DynamicJsonBuffer jsonBufferKeys;
DynamicJsonBuffer jsonBufferMsgs;
JsonArray& msgKeysJSON = jsonBufferKeys.createArray();
JsonArray& msgsJSON = jsonBufferMsgs.createArray();
msgKeysJSON.add("sensortype");
msgKeysJSON.add("value");
msgsJSON.add("humitity");
msgsJSON.add(95);
gcmSendMsg(msgKeysJSON, msgsJSON);
```

**boolean writeRegIds()**

_Description_<br />
```
reads Android registration ids from the array regAndroidIds[] and saves them to the file gcm.txt as JSON object
```

_Signatures_<br />
```
boolean writeRegIds();
```

_Arguments_<br />
```
none
```

_Used global variables_<br />
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```

_Return value_<br />
```
true if the registration ids were successfully saved
false if a file error occured
```

**boolean getRegisteredDevices()**

_Description_<br />
```
reads Android registration ids from the file gcm.txt and stores them in the array regAndroidIds[]
```

_Signatures_<br />
```
boolean getRegisteredDevices();
```

_Arguments_<br />
```
none
```
_Used global variables_<br />
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```

_Return value_<br />
```
true if the registration ids were successfully read
false if a file error occured or if the content of the file was corrupted
```

_Example_<br />
```
if (!getRegisteredDevice()) {
    Serial.println("Failed to read IDs");
} else {
    if (regDevNum != 0) { // Any devices already registered?
        for (int i=0; i<regDevNum; i++) {
            Serial.println("Device #"+String(i)":");
            Serial.println(regAndroidIds[i]);
        }
    }
}
```

**boolean addRegisteredDevice()**

_Description_<br />
```
adds a new Android registration id to the file gcm.txt
```

_Signatures_<br />
```
boolean addRegisteredDevice(String newDeviceID );
```

_Arguments_<br />
```
newDeviceID String containing the registration id
```

_Used global variables_
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```

_Return value_<br />
```
true if the registration id was successfully added
false if the registration id was invalid, if the max number of ids was reached or if a file error occured
```

_Example_<br />
```
String newID = "XXX91bFZIZMVJPeWjfEfaqMOWctyfAOifSl6Tz52BpCVHIsGmJnq7dr8XIAueSV2SsjkTTW_vlhDGOS8t-uuITk3jAe-d8NnYuuzhGdS3jGiXpgJYFAfz1gqndx_yz0zo3cWcLsJ0Usx";
if (!addRegisteredDevice(newID)) {
    Serial.println("Failed to save ID");
} else {
    Serial.println("Successful saved ID");
}
```

**boolean delRegisteredDevice()**

_Description_<br />
```
deletes one or all Android registration id(s) from the file gcm.txt
```

_Signatures_<br />
```
boolean delRegisterDevice();
boolean delRegisterDevice(String delRegId);
boolean delRegisterDevice(int delRegIndex);
```

_Arguments_<br />
```
delRegId String with the registration id to be deleted
delRegIndex Index of the registration id to be deleted
```

_Used global variables_<br />
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```

_Return value_<br />
```
true if the registration id(s) was/were successfully deleted
false if the registration id was not found, if the index was invalid or if a file error occured
```

_Examples_<br />
```
// Delete registration id by the id itself
String delID = "XXX91bFZIZMVJPeWjfEfaqMOWctyfAOifSl6Tz52BpCVHIsGmJnq7dr8XIAueSV2SsjkTTW_vlhDGOS8t-uuITk3jAe-d8NnYuuzhGdS3jGiXpgJYFAfz1gqndx_yz0zo3cWcLsJ0Usx";
if (!delRegisteredDevice(delID)) {
    Serial.println("Failed to delete ID");
} else {
    Serial.println("Successful deleted ID");
}

// Delete registration id at index
int delIndex = 1;
if (!delRegisteredDevice(delIndex)) {
    Serial.println("Failed to delete ID");
} else {
    Serial.println("Successful deleted ID");
}

// Delete all saved registration ids
if (!delRegisteredDevice()) {
    Serial.println("Failed to delete IDs");
} else {
    Serial.println("Successful deleted all IDs");
}
```

**boolean gcmSendOut()**

_Description_<br />
```
sends message to https://android.googleapis.com/gcm/send to request a push notification to all registered Android devices
used internal only
```

_Signatures_<br />
```
boolean gcmSendOut(String data);
```

_Arguments_<br />
```
data String with the Json object containing the reg IDs and data
```

_Used global variables_<br />
```
none
```

_Return value_<br />
```
true if the request was successful send to the GCM server
false if sending the request to the GCM server failed
```

_Examples_<br />
```
used internal only
```
