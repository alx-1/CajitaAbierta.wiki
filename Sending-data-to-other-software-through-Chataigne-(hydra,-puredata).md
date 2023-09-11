# How do I send the sensor data to Hydra/PureData ?

1. Install [Chataigne](https://benjamin.kuperberg.fr/chataigne/en), a free/Libre cross platform modular interface that we will use to receive data from the Cajita Abierta.

2. Download the example : [gimnasiodearte.noisette](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/Chataigne/gimnasiodearte.noisette). Open the content in a file editor and save it as 'gimnasiodearte.noisette' if needed.

3. Open Chataigne and open the example.

4. Click on the osc object, this will bring up the inspector on the right.  Ensure that the incoming and sending arrows are enabled.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/chataigne_osc.png" width="50%" height="50%">

5. Set the port number to send UDP to the software of your choice (Hydra, puredata, etc) 
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/chataigne_inspector.png" width="50%" height="50%">

**Windows specific info** : Install the Bonjour client for windows from this site ! https://support.apple.com/kb/DL999?locale=fr_FR

Also, your Firewall rules might prevent UDP connections on the port. 

Also, recreate the OSC socket on chataigne as disconnecting a previous connection will prevent new connections to it

6.1 Follow these instructions for Hydra : https://github.com/ojack/hydra-osc

Run this code in the hydra browser window : [Hydra code](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/hydra/hydra_osc)

<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/hydra.png" width="50%" height="50%">


6.2 In PureData : (WIP) receive messages on the specified port



