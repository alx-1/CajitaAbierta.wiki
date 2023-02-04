ESP32 based sensor board for live midi interface or recording sensor data and playing it back.

Sensors are : air pressure (breath pressure), Accelerometer (XYZ angle and acceleration on the three axis), 4 analog sensor inputs (extendable)

Configuration is done through a web portal on the ESP32.

[Demo with the Lemondrop](https://github.com/alx-1/CajitaAbierta/blob/main/hardware/dude.MOV)

```mermaid
graph TD;
    Start-->WiFI found-->Yes-->Send data to server;
    Start-->;
    B-->D;
    C-->D;
```