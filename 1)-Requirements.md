### ESP8266<br />![IDE-1](http://desire.giesecke.tk/wp-content/uploads/IDE-1-300x245.png)

This code is written for the Arduino IDE, it is not usable for LUA or other coding solutions for the ESP8266 modules. But of course it can be used as a base to write something similar.<br />
This code requires an additional library to handle JSON objects.<br />
I used _**ArduinoJSON**_, a nicely written and well working library to deal with JSON objects, JSON arrays, encoding and decoding. All credits for the _**ArduinoJson**_ library go to Benoit Blanchon.
<br />You can get it from: [Blog on Good Code Smell](http://blog.benoitblanchon.fr/arduino-json-v5-0/) - [Github sources](https://github.com/bblanchon/ArduinoJson)<br />
Install the library as explained in the _**ArduinoJson**_ Wiki: [Using the library with Arduino](https://github.com/bblanchon/ArduinoJson/wiki/Using%20the%20library%20with%20Arduino)<br />
[![IR-Sender-1](http://desire.giesecke.tk/wp-content/uploads/IR-Sender-1-225x300.jpg)](http://desire.giesecke.tk/wp-content/uploads/IR-Sender-1.jpg)I used an [Adafruit HUZZAH ESP8266](https://www.adafruit.com/products/2471) module to test this code. This breakout is a little bit more expensive than other available ESP8266 breakouts, but I like it because I can power it direct with 5V and it has a 5V compatible serial connection. But the functions will work on any ESP8266 module as long as you program it with the Arduino IDE. For testing I connected the module to the local WiFi and my Android phone and tablet were connected to the same WiFi while doing the registration process. As my local internet provider I doesn't allow to forward port 80 to a server on my local lan, I could not test it with an public domain name. But it should be working the same.

### Android

* Android Studio (or Eclipse) is required to build the test application.
* At least one Android phone or tablet to test the functions.
* The small application I used to test the functions is a slightly changed version of the application provided by [Android Push Notification using Google Cloud Messaging (GCM) – Part 2](http://androidsrc.net/android-push-notification-using-google-cloud-messaging-gcm-part-2/)