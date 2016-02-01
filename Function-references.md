Beside of the webserver, only 5 functions are needed for the GCM functionality and handling of the registration ids:<br /><br />
**boolean gcmSendMsg()**

_Description_<br />
`sends message to https://android.googleapis.com/gcm/send to request a push notification to all registered Android devices`

_Arguments_<br />
`pushMessageIds[] Json array with the key(s) for the message(s)<br />
pushMessages[] Json with the message(s)`

_Used_ _global_ _variables_<br />
`Global string array *regAndroidIds[]* contains the ids<br />
Global int *regDevNum* contains number of devices`

_Return value_<br />
`true if the request was successful send to the GCM server<br />
false if sending the request to the GCM server failed`

_Example_<br />
`// Create messages and keys as JSON arrays<br />
DynamicJsonBuffer jsonBufferKeys;<br />
DynamicJsonBuffer jsonBufferMsgs;<br />
JsonArray& msgKeysJSON = jsonBufferKeys.createArray();<br />
JsonArray& msgsJSON = jsonBufferMsgs.createArray();<br />
msgKeysJSON.add("sensortype");<br />
msgKeysJSON.add("value");<br />
msgsJSON.add("humitity");<br />
msgsJSON.add(95);<br />
gcmSendMsg(msgKeysJSON, msgsJSON);`

  **boolean writeRegIds()** _Description_

<pre class="lang:default decode:true ">reads Android registration ids from the array regAndroidIds[] and saves them to the file gcm.txt as JSON object</pre>

_Arguments_

<pre class="lang:default decode:true ">none</pre>

_Used global variables_

<pre class="lang:default decode:true ">Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices</pre>

_Return value_

<pre class="lang:default decode:true">true if the registration ids were successfully saved
false if a file error occured</pre>

  **boolean getRegisteredDevices()** _Description_

<pre class="lang:default decode:true ">reads Android registration ids from the file gcm.txt and stores them in the array regAndroidIds[]</pre>

_Arguments_

<pre class="lang:default decode:true ">none</pre>

_Used global variables_

<pre class="lang:default decode:true ">Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices</pre>

_Return value_

<pre class="lang:default decode:true">true if the registration ids were successfully read
false if a file error occured or if the content of the file was corrupted</pre>

_Example_

<pre class="lang:c++ decode:true">if (!getRegisteredDevice()) {
    Serial.println("Failed to read IDs");
} else {
    if (regDevNum != 0) { // Any devices already registered?
        for (int i=0; i<regDevNum; i++) {
            Serial.println("Device #"+String(i)":");
            Serial.println(regAndroidIds[i]);
        }
    }
}</pre>

  **boolean addRegisteredDevice()** _Description_

<pre class="lang:default decode:true ">adds a new Android registration id to the file gcm.txt</pre>

_Arguments_

<pre class="lang:default decode:true">newDeviceID String containing the registration id</pre>

_Used global variables_

<pre class="lang:default decode:true ">Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices</pre>

_Return value_

<pre class="lang:default decode:true">true if the registration id was successfully added
false if the registration id was invalid, if the max number of ids was reached or if a file error occured</pre>

_Example_

<pre class="lang:default decode:true ">String newID = "XXX91bFZIZMVJPeWjfEfaqMOWctyfAOifSl6Tz52BpCVHIsGmJnq7dr8XIAueSV2SsjkTTW_vlhDGOS8t-uuITk3jAe-d8NnYuuzhGdS3jGiXpgJYFAfz1gqndx_yz0zo3cWcLsJ0Usx";
if (!addRegisteredDevice(newID)) {
    Serial.println("Failed to save ID");
} else {
    Serial.println("Successful saved ID");
}</pre>

  **boolean delRegisteredDevice()** _Description_

<pre class="lang:default decode:true ">deletes one or all Android registration id(s) from the file gcm.txt</pre>

_Signatures_

<pre class="lang:default decode:true ">boolean delRegisterDevice();
boolean delRegisterDevice(String delRegId);
boolean delRegisterDevice(int delRegIndex);
</pre>

_Arguments_

<pre class="lang:default decode:true">delRegId String with the registration id to be deleted
delRegIndex Index of the registration id to be deleted</pre>

_Used global variables_

<pre class="lang:default decode:true ">Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices</pre>

_Return value_

<pre class="lang:default decode:true">true if the registration id(s) was/were successfully deleted
false if the registration id was not found, if the index was invalid or if a file error occured</pre>

_Examples_

<pre class="lang:default decode:true">// Delete registration id by the id itself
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
}</pre>