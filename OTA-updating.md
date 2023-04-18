OTA installation guide

0. In order to upload the [cajita abierta binary ](https://github.com/alx-1/CajitaAbierta/blob/main/software/cajita_abierta/tdlf_cajita_abierta.bin), you will first need to install the OTAWebUpdater.  Once this is done, you can use the cajita abierta OTA accessible in the firmware page of the configuration portal.

1. You will need to program your Arduino through the serial port with the OTAWebUpdater example found in File -> Examples -> ArduinoOTA -> OTAWebUpdater.  Change the credentials (ssid and password) for your home network. Make sure your home network is 2.4GHz bandwidth as the esp32 does not work with 5GHz.

<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/OTAWebUpdater_change_credentials.png" width="50%" height="50%">

2.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/serial_monitor_connected_to_network.png" width="50%" height="50%">

3. Note the IP address and enter it as an address on your browser which also needs to be logged in to the same network ('link' in my case).

<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/open_address_from_browser.png" width="50%" height="50%">


4. The user and passord is 'admin' 

<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/login_to_the_esp32.png" width="50%" height="50%">


5.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/tdlf_cajita_abierta_binary.png" width="50%" height="50%">



6. Find and upload the binary file from your computer.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/web_updating.png" width="50%" height="50%">



7. Success in the serial monitor, you can connect to the 'cajita abierta' portal in about 2 minutes and start configuring it 
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/serial_monitor_upload_success.png" width="50%" height="50%">

