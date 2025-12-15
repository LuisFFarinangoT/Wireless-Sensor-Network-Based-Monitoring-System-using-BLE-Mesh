#  Wireless Sensor Network Based Monitoring System using BLE Mesh

ESP32 BLE Mesh implementation using Sensor Server model ESP-IDF.  
Sensor data are obtained using ADC ESP32 internal module and send to a Real-time data visualization mobile/web dashboard using nRF Mesh API and Firebase.




---

##  Connection diagram
- Sensor are placed at pin 34 and 36 
- pin 34 
    - present input voltage 0x0059
- pin 36
    - Present output voltage 0x005D
- Every node has 2 sensor
- Vcc is external   
![alt text](/Diagrams/ESP32_sensor_connection.png)
---
##  BLE Mesh implementation
* Firmware for **Sensor Server** in a node
* BLE Mesh Device Properties
    - present input voltage
    - present output  voltage
* Provisioning nodes using nRF Mesh mobile app 
* Forwarding data to server/cloud using a smartphone
* AppKey and Netkey Persistency even after a node reboots 


