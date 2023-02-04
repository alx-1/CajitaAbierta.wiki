ESP32 based sensor board for live midi interface or recording sensor data and playing it back.

Sensors are : air pressure (breath pressure), Accelerometer (XYZ angle and acceleration on the three axis), 4 analog sensor inputs (extendable)

Configuration is done through a web portal on the ESP32.

[Demo with the Lemondrop](https://github.com/alx-1/CajitaAbierta/blob/main/hardware/dude.MOV)

```mermaid
graph TD;
    Start-->WiFI_found-->Open_Socket_to_server-->Send_data_to_server;
    Start-->WiFI_not_found-->Open_AP_CajitaAbierta-->HTML_Index_WifiConfig-->Start;
    Start-->ConfigureButton-->Open_AP_CajitaAbierta;
    Open_AP_CajitaAbierta-->HTML_SensorConfig;
    Open_AP_CajitaAbierta-->HTML_Update_firmware;
    HTML_SensorConfig-->BreathPressureSensor;
    HTML_SensorConfig-->Accelerometer(X,Y,Z);
    HTML_SensorConfig-->AnalogSensors;

```