## Proposed System
we built a close loop on/off feedback control system. The purpose of this system is to keep the attic area relatively cool during the summertime.
* **Sensors used in the system**  
Two DHT22 sensors for temperature and humidity measurement  
Photoresistor for light-level detection
* **Controller used in the system**  
ESP32 micro-controller with Bluetooth and Wi-Fi features
* **Fan status determination**  
Based on three conditions:  
Light level reading higher than 1500 (adjustable)  
The temperature difference between the attic and top floor is greater than 5˚C  
Attic area temperature greater than 35˚C
* **Relay and fan control**  
5V driven relay and Arduino Uno used in prototype due to supply chain issues  
ESP32 sends a 3.3V digital output signal to Arduino Uno, which sends 5V digital signal to the relay to activate the cooling fan  
The extension cord connected to the relay supplies 120VAC power to the fan
* **Web server and data collection**  
Thingspeak is used as a web server because it supports the MQTT protocol used on ESP32  
Five graphs show data tendencies: Attic Temperature, Top Floor Temperature, Top Floor Light Level, Differential Temperature, and Fan Status  
Data is sent to the server for statistic and indication purposes
* **Email notification**  
Users receive an email notifications when the cooling fan is turned on  
A free account allows for two email notifications every half hour;  
a paid membership is required for more frequent notifications
* **Design considerations**  
Cost efficiency  
Meeting functionality and performance expectations  
Adaptation to supply chain issues during the equipment selection process.

