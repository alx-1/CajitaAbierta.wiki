<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/cajita_abierta_01.JPG" width="50%" height="50%">

## ESP32-based sensor and actuator board for capturing live sensor data and playback, controlling lights and motors.

Sensors implemented so far : Air pressure (breath pressure), Accelerometer (XYZ angle and acceleration on the three axis), breathing sensors, Analog sensors inputs such as light and Carbon Monoxide (extendable). 

Can send data to : Hydra, Chataigne, ossia, touchoscserver and the Technologies de la fête server module.


# HOWTOS 

[Connecting to the CajitaAbierta for the first time] (https://github.com/alx-1/CajitaAbierta/wiki/WiFI-connection)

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