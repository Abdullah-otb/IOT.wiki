### Introduction
The ICP2 was about Heart Beat Monitoring over Internet using Arduino and ThingSpeak.

### Objectives
Task1: Create a heartbeat module to display heartbeats on LCD.
Task2: Connect Wifi Module(ESP-8266) and to transmit the data to ThingSpeak.

### Workflow & Approaches & Methods
Connect Puls Sensor and LCD module to Arduino so the BPM can display on LCD.
Connect Wifi Module(ESP-8266) to Arduino and configure the SSID-WiFiname and password in the code.
Create an account and a channel on ThingSpeak site.
Integrate the API key to the code and monitor the data via ThingSpeak site. Web
Download the ThingView and install the app on our cellphone.
Monitor the data on our device. Android
### Circuit Diagram
Breadboard CircuitDiagram

Video


### Parameters
SoftwareSerial esp8266(9,10) can set the virtual RX and TX pin on pin 9 and pin 10.
The default RX and TX pins of Arduino are pin 0 and 1 but if you want to enable it at other pins that you will have to use the software serial library.

### Evaluation & Discussion
We tried to verify the code, but the compiler gave us an error about the LiquidCrystal_PCF8574.h at the beginning. After installing the library, we can verify and upload the code to Arduino.

### Conclusion
We spend most our our time to troubleshoot the LCD library error and the Wifi connection problem. Finally, we are able to display the heartbeat on LCD and transmit the heartbeat data to ThingSpeak.

## Reference
http://forum.fritzing.org/t/pulse-sensor-amped/4528/12