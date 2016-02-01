I will not go into every detail of the Android code and focus only on a few code parts that are important to the functionality. 

**AndroidManifest.xml**<br />
It is important to add here the permissions that the application needs to connect to the Internet and receive the GCM messages:
```
<!-- For accessing Internet -->
<uses-permission android:name="android.permission.INTERNET"/>
<!-- For checking current network state -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<!-- For waking device from sleep for showing notification -->
<uses-permission android:name="android.permission.WAKE_LOCK"/>
<!-- For vibrating device -->
<uses-permission android:name="android.permission.VIBRATE"/>
<!-- For receiving GCM messages -->
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
<!-- For protecting GCM messages so that only your app can receive them -->
<permission
    android:name="com.androidsrc.gcmsample.permission.C2D_MESSAGE"
    android:protectionLevel="signature" />
<uses-permission android:name="com.androidsrc.gcmsample.permission.C2D_MESSAGE" />
```
The receiver class for the GCM push notifications needs to be registered here as well:
```
<receiver
  android:name=".GCMBroadcastReceiver"
  android:permission="com.google.android.c2dm.permission.SEND" >
  <intent-filter>
    <action android:name="com.google.android.c2dm.intent.RECEIVE" />
    <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
    <category android:name="tk.giesecke.gcm_esp8266" />
  </intent-filter>
</receiver>
```

**MainActivity.java**<br />
In onCreate() we ask for permission to access the internet and check if the device is already registered to the GCM service:
```
    // Enable access to internet
    if (Build.VERSION.SDK_INT > 9) {
      /** ThreadPolicy to get permission to access internet */
      StrictMode.ThreadPolicy policy = new StrictMode.ThreadPolicy.Builder().permitAll().build();
      StrictMode.setThreadPolicy(policy);
    }
.....
    // Read saved registration id from shared preferences.
    gcmRegId = getSharedPreferences().getString(PREF_GCM_REG_ID, "");

    if (TextUtils.isEmpty(gcmRegId)) {
      showHideButtons(false);
    }else{
      showHideButtons(true);
      regIdView.setText(gcmRegId);
      Toast.makeText(getApplicationContext(),
          "Already registered with GCM", Toast.LENGTH_SHORT).show();
    }
```
In onResume() we register to the broadcast message from the GCM push receiver :
```
    // Register the receiver for messages from UDP & GCM listener
    if (activityReceiver != null) {
      //Create an intent filter to listen to the broadcast sent with the action "ACTION_STRING_ACTIVITY"
      IntentFilter intentFilter = new IntentFilter(GCMIntentService.BROADCAST_RECEIVED);
      //Map the intent filter to the receiver
      registerReceiver(activityReceiver, intentFilter);
    }
```
In onPause() we unregister from the broadcast messages:
```
    // Unregister the receiver for messages from GCM listener
    unregisterReceiver(activityReceiver);
```
In onClick I added the handling of the different buttons. The communication itself is handled in an AsyncTask in the background by calling
```
new WebServerTask().execute("/?di=" + gcmRegId);
```
This example is to delete the registration ID from the ESP8266\. The command is given to the AsyncTask as an string argument. For listing the registered devices the command looks like
```
new WebServerTask().execute("/?l");
```
The webServerTask contacts the ESP8266 (or the GCM server for the initial registration) in the background without blocking the UI. As the AsyncTask cannot update the UI directly it calls activityUpdate which will run on the UI thread and can do the updates.
```
private class WebServerTask extends AsyncTask<String, Void, JSONObject> {
    @Override
    protected JSONObject doInBackground(String... params) {
        URL url = null;
        // Build url to register GCM ID
        String espURL = WEB_SERVER_URL + params[0];
        try {
            url = new URL(espURL);
        } catch (MalformedURLException e) {
            e.printStackTrace();
            handler.sendEmptyMessage(MSG_REGISTER_WEB_SERVER_FAILURE);
        }
        JSONObject jsonResult = null;

        HttpURLConnection conn = null;
        try {
            assert url != null;
            conn = (HttpURLConnection) url.openConnection();
            conn.setDoOutput(true);
            conn.setUseCaches(false);
            conn.setRequestMethod("GET");
            conn.setRequestProperty("Content-Type",
                "application/x-www-form-urlencoded;charset=UTF-8");

            int status = conn.getResponseCode();
            String response = conn.getResponseMessage();
            if (status == 200) {
                // Request success
                if (params[0].startsWith("/?regid=")) {
                    handler.sendEmptyMessage(MSG_REGISTER_WEB_SERVER_SUCCESS);
                }
                response = readStream(conn.getInputStream());
            }
            try {
                jsonResult = new JSONObject(response);
            } catch (JSONException e) {
                jsonResult = null;
            }
        } catch (IOException io) {
            io.printStackTrace();
            handler.sendEmptyMessage(MSG_REGISTER_WEB_SERVER_FAILURE);
        } finally {
            if (conn != null) {
                conn.disconnect();
            }
        }
        return jsonResult;
    }

    protected void onPostExecute(JSONObject result) {
        activityUpdate(result);
    }
}
```
In activityUpdate the response from the ESP8266 (which is a JSON object) is analyzed and the results are shown on the UI below the buttons.
```
  private void activityUpdate(final JSONObject result) {
    runOnUiThread(new Runnable() {
      @SuppressWarnings("deprecation")
      @Override
      public void run() {
        String jsonValue = "";
        String uiText;
        if (result != null) {
          uiText = "Result: ";
          try {
            jsonValue = result.getString("result");
            uiText += jsonValue + "\n";
          } catch (JSONException e) {
            uiText += "missing\n";
          }
          if (jsonValue.equalsIgnoreCase("success")) {
            if (result.has("num")) { // We got a list of registered devices
              uiText += "List of registered devices:\n";
              int numDevices = 0;
              try {
                numDevices = result.getInt("num");
              } catch (JSONException e) {
              }
              for (int i=0; i<numDevices; i++) {
                try {
                  jsonValue = result.getString(Integer.toString(i));
                  uiText += "Device index " + Integer.toString(i) + " :\n" + jsonValue + "\n";
                } catch (JSONException e) {
                }
              }
            }
          } else {
            try {
              jsonValue = result.getString("reason");
              uiText += "Reason: " + jsonValue + "\n";
            } catch (JSONException e) {
              uiText += "unknown\n";
            }
          }

        } else {
          uiText = "No response";
        }
        regIdView.setText(uiText);
      }
    });
  }
```
activityReceiver is a broadcast receiver which is triggered by GCMIntentService if a GCM push notification has arrived.
```
  private final BroadcastReceiver activityReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
      String message = "Received from " +
          intent.getStringExtra("sender") +
          " the message\n" +
          intent.getStringExtra("message");

      updateUIHandler.post(new updateUI(message));
    }
  };
```
Similar to the webServerTask the broadcast receiver cannot update the UI directly. To do this the updateUIHandler is used to call updateUI.
```
  class updateUI implements Runnable {
    private final String msg;

    public updateUI(String str) {
      this.msg = str;
    }

    @Override
    public void run() {
      regIdView.setText(msg);
    }
  }
```

**GCMBroadcastReceiver.java**<br />
This broadcast receiver is called by the Android OS when a GCM push notification arrives. It activates the GCMIntentService to handle the incoming notification. I used here the original code from [Android Push Notification using Google Cloud Messaging (GCM) – Part 2](http://androidsrc.net/android-push-notification-using-google-cloud-messaging-gcm-part-2/) without any changes. 

**GCMIntentService.java**<br />
This intent service handles the incoming push notifications. I added to the original code a broadcast sender to inform the MainActivity.
```
  //send broadcast from activity to all receivers listening to the action "ACTION_STRING_ACTIVITY"
  private void sendGCMBroadcast(String msgReceived) {
    Intent broadCastIntent = new Intent();
    broadCastIntent.setAction(BROADCAST_RECEIVED);
    broadCastIntent.putExtra("sender", "GCM");
    broadCastIntent.putExtra("message", msgReceived);
    sendBroadcast(broadCastIntent);
  }
```