This code is only an example for the implementation of the GCM functions into your own code. Two important things are required to get the GCM functions to work:
*   within setup() you mount the file system by adding
```
// Initialize file system.
SPIFFS.begin();
```
*   you need to start the server to handle incoming registration messages
```
// Start the web server to serve incoming requests
server.begin();
```

I will only go into details of the webServer function which will handle the registration, listing and deletion of IDs. 

**void webServer()**<br />
_Description_
```
receives commands from web client or Android device
```
_Arguments_
```
_httpClient_ WiFiClient of the connecting client
```
_Used global variables_
```
Global string array *regAndroidIds[]* contains the ids
Global int *regDevNum* contains number of devices
```
_Return value_
```
none
```
_Example_
```
/**
setup
Initialize application
called once after reboot
*/
void setup() {
    WiFi.disconnect();
    WiFi.mode(WIFI_STA);
    WiFi.config(ipAddr, ipGateWay, ipSubNet);
    WiFi.begin(ssid, password);
    int connectTimeout = 0;
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        connectTimeout++;
        if (connectTimeout > 60) { //Wait for 30 seconds to connect
            ESP.reset();
        }
    }
    // Initialize the file system
    SPIFFS.begin();
    // Start the web server to serve incoming requests
    server.begin();
}

/**
loop
main program loop
wait for connection to web server
for testing purpose sends every minute a GCM notification to
registered Android devices
*/
void loop() {
    // Handle new client request on HTTP server if available
    WiFiClient client = server.available();
    if (client) {
        webServer(client);
    }
}
```
_URL arguments_<br />
Commands are send together with the URL. Lets assume your ESP8266 is connected with the IP address 192.168.0.148\. Then the URL together with a command would look like _**http://192.168.0.148/?l**_ for the command to list all registered device IDs.  Supported commands are:

*   Register a new id
    *   <url>/?regid=<android registration id> with length 140 letter, no leading/trailing <">
*   List registered ids
    *   <url>/?l
*   Delete all registered ids
    *   <url>/?da
*   Delete specific registered id by 140 letter registration id
    *   <url>/?di=<android registration id> with length 140 characters, no leading/trailing <">
*   Delete specific registered index
    *   <url>/?dx=<index>
*   Send broadcast message to all registered devices
    *   <url>/?s={"msgkeys":["key1","key2"],"msgs":["msg1","msg2"]}

URL examples
```
192.168.0.148/?l
    returns
    {"result":"success","0":"***ANDROID_REG_ID***","num":1}

192.168.0.148/?regid=APA91bHq3iaH0UqYadNegxi5lP0Li0lvumQvvKJS7GxtT9P0zkU-...-S6EOpbS
    returns
    {"result":"success","0":"***ANDROID_REG_ID***","num":1}

192.168.0.148/?da
    returns
    {"result":"success"}

192.168.0.148/?s={"msgkeys":["message","timestamp"],"msgs":["Hello world","Christmas 2015"]}
    sends {"message":"Hello world","timestamp":"Christmas 2015"} to all registered devices
    returns
    {"result":"success","response":"{\"multicast_id\":6404311408057644811,\"success\":3,\"failure\":0,\"canonical_ids\":0,\"results\":[{\"message_id\":\"0:1453965670295623%adf4b72ff9fd7ecd\"},{\"message_id\":\"0:1453965670295621%adf4b72ff9fd7ecd\"},{\"message_id\":\"0:1453965670295907%cbe2ca3ff9fd7ecd\"}]}"}
```

In the example code I implemented a simple webserver that handles all 6 commands, here are some comments about the code: The declaration:
```
void webServer(WiFiClient httpClient) {
```
Preparation of JSON object that will be used to send a response to the client. Here we wait 3 seconds to get the request body from the client. If there is no request body sent we respond with a timeout failure and close the connection
```
  String s = "HTTP/1.1 200 OK\r\nAccess-Control-Allow-Origin: *\r\nContent-Type: application/json\r\n\r\n";
  int waitTimeOut = 0;

  DynamicJsonBuffer jsonBuffer;

  // Prepare json object for the response
  JsonObject& root = jsonBuffer.createObject();

  // Wait until the client sends some data
  while (!httpClient.available()) {
    delay(1);
    waitTimeOut++;
    if (waitTimeOut > 3000) { // If no response for 3 seconds return
      root["result"] = "timeout";
      root["reason"] = "Timeout while waiting for data from client";
      String jsonString;
      root.printTo(jsonString);
      s += jsonString;
      httpClient.print(s);
      httpClient.flush();
      httpClient.stop();
      return;
    }
  }

  root["result"] = "success";
```
Read the request body from the client, which should have the command and parameters.
```
  // Read the first line of the request
  String req = httpClient.readStringUntil('\r');
```
We reduce the received data to the command and parameters only by finding the first occurence of "/" which is the start of the command and deleting the last 9 characters.
```
  req = req.substring(req.indexOf("/"),req.length()-9);
```
Check if the command is "Register new device". If yes, then we isolate the Android registration ID from the string and save it in regID
```
  // Registration of new device
  if (req.substring(0, 8) == "/?regid=") {
    String regID = req.substring(8,req.length());
```
If the length of the Android registration ID is correct we add it to the list of registered devices. If addRegisterDevice() was successfull we return "success" together with an updated list of registered devices. If addRegisterDevice() returns with a failure, the failure description is hold in the variable failReason. This could be one of the following reasons:
*   Maximum number of devices already registered
*   Device ID was already registered
*   File IO error (which would be a fatal error and the sign of a hardware problem with your ESP module)
```
    // Check if length of ID is correct
    if (regID.length() != 140) {
      root["result"] = "invalid";
      root["reason"] = "Length of ID is wrong";
    } else {
      // Try to save ID 
      if (!addRegisteredDevice(regID)) {
        root["result"] = "failed";
        root["reason"] = failReason;
      } else {
        root["result"] = "success";
        getRegisteredDevices();
        for (int i=0; i<regDevNum; i++) {
          root[String(i)] = regAndroidIds[i];
        }
        root["num"] = regDevNum;
      }
    }
```
Next we check if the command is "List registered devices" and return the list of registered devices or an error message. An error could be:
*   No devices registered yet
*   File IO error (which would be a fatal error and the sign of a hardware problem with your ESP module)
```
  // Send list of registered devices
  } else if (req.substring(0, 3) == "/?l"){
    if (getRegisteredDevices()) {
      if (regDevNum != 0) { // Any devices already registered?
        for (int i=0; i<regDevNum; i++) {
          root[String(i)] = regAndroidIds[i];
        }
      }
      root["num"] = regDevNum;
      root["result"] = "success";
    } else {
      root["result"] = "failed";
      root["reason"] = failReason;
    }
```
Next we check if the command is "Delete one or all registered devices" and which type of delete request it is. The first letter after the command "/?d" is the type of delete command
*   a - delete all registered IDs
*   i - delete specific ID by given ID
*   x - delete ID at specific index
```
  // Delete one or all registered device
  } else if (req.substring(0, 3) == "/?d"){
    String delReq = req.substring(3,4);
```
If the request is "delete all", we simple call delRegisteredDevice() with the first parameter set to true.
```
    if (delReq == "a") { // Delete all registered devices
      if (delRegisteredDevice(true, "", 9999)) {
        root["result"] = "success";
      } else {
        root["result"] = "failed";
        root["reason"] = failReason;
    }
```
If the request is "delete specific ID", we extract the ID from the command line and then call delRegisteredDevice() with the second parameter containing the ID we want to delete
```
    } else if (delReq == "i") {
      String delRegId = req.substring(5,146);
      delRegId.trim();
      if (delRegisteredDevice(false, delRegId, 9999)) {
        root["result"] = "success";
      } else {
        root["result"] = "failed";
        root["reason"] = failReason;
      }
```
If the request is "delete ID at index", we extract the index from the command line, check if it is valid and then call delRegisterDevice() with the third parameter containing the index we want to delete
```
    } else if (delReq == "x") {
      int delRegIndex = req.substring(5,req.length()).toInt();
      if ((delRegIndex < 0) || (delRegIndex > MAX_DEVICE_NUM-1)) {
        root["result"] = "invalid";
        root["reason"] = "Index out of range";
      } else {
        if (delRegisteredDevice(false, "", delRegIndex)) {
          root["result"] = "success";
        } else {
          root["result"] = "failed";
          root["reason"] = failReason;
        }
      }
    }
```
And at last we add the updated list of devices to the response
```
    // Send list of registered devices
    if (getRegisteredDevices()) {
      if (regDevNum != 0) { // Any devices already registered?
        for (int i=0; i<regDevNum; i++) {
          root[String(i)] = regAndroidIds[i];
        }
      }
      root["num"] = regDevNum;
    }
```
The last part of the webServer function handles requests to send push messages to the registered devices. I chose a Json formatted string for the key names and messages. Key names must be always strings, but the messages can be all kind of variables. You can use Boolean, Integer, Float, Char, String, ... for a message.
```
  // Send broadcast message to all registered devices
  // Message must be a string in valid JSON format
  // e.g. {"msgkeys":["key1","key2"],"msgs":["msg1","msg2"]}
  } else if (req.substring(0, 3) == "/?s"){
```
Extract the JSON formatted string from the request, reformat if necessary and parse the string into a Json object
```
    String jsonMsgs = req.substring(4,req.length());
    jsonMsgs.trim();
    jsonMsgs.replace("%22","\""); // " might have been replaced with %22 by the browser
    jsonMsgs.replace("%20"," "); // <space> might have been replaced with %22 by the browser
    jsonMsgs.replace("%27","'"); // ' might have been replaced with %22 by the browser
    // Convert message into JSON object
    DynamicJsonBuffer jsonBuffer;
    JsonObject& regJSON = jsonBuffer.parseObject(jsonMsgs);
```
Check if the parsing was successful and if the Json object has the required keys "msgkeys" and "msgs".
```
    if (regJSON.success()) {// Found some entries
      root["result"] = "invalid";
      if (regJSON.containsKey("msgkeys")) {
        if (regJSON.containsKey("msgs")) {
```
If all is ok create the Json arrays with the key names and the message values, then call gcmSendMsg to send the push request to the GCM server.
```
          JsonArray& msgKeysJSON = regJSON["msgkeys"];
          JsonArray& msgsJSON = regJSON["msgs"];
          if (gcmSendMsg(msgKeysJSON, msgsJSON)) {
            root["result"] = "success";
          } else {
            root["response"] = failReason;
          }
```
Finally some error handling:
```
        } else {
          root["reason"] = "JSON key msgs is missing";
        }
      } else {
        root["reason"] = "JSON key msgkeys is missing";
      }
    } else {
      root["result"] = "invalid";
      root["reason"] = "Invalid JSON message";
    }
```
If we couldn't find any valid command we respond with an error
```
  } else {
    root["result"] = "invalid";
    root["reason"] = "Invalid command";
  }
```
Last step is to send the response back to the connected client and close the connection.
```
  String jsonString;
  root.printTo(jsonString);
  s += jsonString;
  httpClient.print(s);
  httpClient.flush();
  httpClient.stop();
}
```
The response is again a Json formatted string. It always has the key "result", which tells whether the command was successful or failed. If there was a problem the key "reason" will give more information about the failure.