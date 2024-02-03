# About
The pit will have "[ESP8266 NodeMCU LUA CH340 ESP-12E WiFi Internet Development Board](https://www.amazon.com/ESP8266-Internet-Development-Wireless-Micropython/dp/B07RNX3W9J/ref=sr_1_5?)"s to control all of the RGB Strips. Currently we have a generic white box, an arduino, and a music sensitive box controlling our current strips. The ESP8266 Controller is programmable and can be controlled over wifi which blows all of our current options out of the water.
# Setting Up Environment
[External Documentation](https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/)
1) In your Arduino IDE, go to File > Preferences
1) Enter ```http://arduino.esp8266.com/stable/package_esp8266com_index.json``` into the “Additional Boards Manager URLs” field as shown in the figure below. Then, click the “OK” button:

# Connecting to WiFi
First, you need to install drivers so setup ESP8266 Board on Arduino IDE with [this repo](https://github.com/esp8266/Arduino#installing-with-boards-manager)'s instructions
- [GT LAWN Device Manager](https://portal.lawn.gatech.edu/devices)
- [Long term device registration form](https://gatech.service-now.com/home/?id=sc_cat_item&sys_id=d24c4f58db0ad854fc9efe8d0f9619b6)
### Getting Mac IP
run this script in the arduino IDE when connected to the controller:
```
#include <ESP8266WiFi.h>
 
void setup () {
   Serial.begin(115200);
   Serial.println("\nMAC: " + WiFi.macAddress());
}
 
void loop(){}
```
Go to serial monitor and it should give you an output like this:
<img width="954" alt="Screenshot 2023-07-07 at 5 17 41 PM" src="https://github.com/GTKappaSig/pit/assets/17306743/88eb2f99-6250-4873-ae69-c2e638c37330">
### Connecting to WIFI
```
#include <ESP8266WiFi.h>        // Include the Wi-Fi library

const char* ssid     = "SSID";         // The SSID (name) of the Wi-Fi network you want to connect to
const char* password = "PASSWORD";     // The password of the Wi-Fi network

void setup() {
  Serial.begin(115200);         // Start the Serial communication to send messages to the computer
  delay(10);
  Serial.println('\n');
  
  WiFi.begin(ssid, password);             // Connect to the network
  Serial.print("Connecting to ");
  Serial.print(ssid); Serial.println(" ...");

  int i = 0;
  while (WiFi.status() != WL_CONNECTED) { // Wait for the Wi-Fi to connect
    delay(1000);
    Serial.print(++i); Serial.print(' ');
  }

  Serial.println('\n');
  Serial.println("Connection established!");  
  Serial.print("IP address:\t");
  Serial.println(WiFi.localIP());         // Send the IP address of the ESP8266 to the computer
}

void loop() { }
```
# Install WLED
[WLED Install Website](https://install.wled.me)

[Compile](https://kno.wled.ge/advanced/compiling-wled/) & upload WLED with the [autosave usermod](https://github.com/Aircoookie/WLED/issues/1926) 

mainly add this line: `-D USERMOD_AUTO_SAVE`

modify `default_envs` to just `default_envs = nodemcuv2, esp8266_2m`
# Setup
setup correct leds and skips init. Color order: `RGB`. GPIO: `5`
## DJ Background
- 583 leds
- native ip: `169.254.1.116`
- static ip: `169.254.1.69`
- MAC: `BC:FF:4D:5F:93:96`
## KSig Sign
- 379 leds (skip first 2)
- native ip: `169.254.1.125`
- static ip: `169.254.1.70`
## Seats
- 420 leds
- native ip: `169.254.1.103`
- static ip: `169.254.1.71`
## Bar
- ? leds
- native ip: `169.254.1.129`
- static ip: `169.254.1.72`
## Pool
- 1-ish leds
- native ip: `169.254.1.108`
- static ip: `169.254.1.73`
# Links
- [WS2811 Documentation](https://cdn-shop.adafruit.com/datasheets/WS2811.pdf)
- [LedFX](https://ledfx.readthedocs.io)