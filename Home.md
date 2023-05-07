<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/cajita_abierta_01.JPG" width="50%" height="50%">

## ESP32 based sensor board for live midi interface or recording sensor data and playing it back.

Sensors : air pressure (breath pressure), Accelerometer (XYZ angle and acceleration on the three axis), 4 analog sensor inputs (extendable)

Configuration is done through a web portal on the ESP32.

# HOWTOS 

[Opening and using the configuration portal ](https://youtu.be/AjAz8ywMxI4)

['Over The Air' (OTA) updating](https://github.com/alx-1/CajitaAbierta/wiki/OTA-updating)

[Sending data to Hydra, PureData](https://github.com/alx-1/CajitaAbierta/wiki/Sending-data-to-other-software-through-Chataigne-(hydra,-puredata))

[Sending data to ossia](https://github.com/alx-1/CajitaAbierta/wiki/ossia)


[Demo with the Lemondrop](https://github.com/alx-1/CajitaAbierta/blob/main/hardware/dude.MOV)

```mermaid
graph TD;
    Start-->WiFI_found-->Open_Socket_to_server-->Send_data_to_server;
    Start-->WiFI_not_found-->Open_AP_CajitaAbierta-->HTML_Index_WiFIConfig-->Start;
    Start-->ConfigureButton-->Open_AP_CajitaAbierta;
    Open_AP_CajitaAbierta-->HTML_SensorConfig;
    Open_AP_CajitaAbierta-->HTML_Update_firmware-->Save;
    Open_AP_CajitaAbierta-->HTML_Recording_mode-->Save;
    HTML_SensorConfig-->BreathPressureSensor-->Save;
    HTML_SensorConfig-->Accelerometer_X_Y_Z_TAP-->Save;
    HTML_SensorConfig-->AnalogSensors-->Save;
    Save-->Start;

```