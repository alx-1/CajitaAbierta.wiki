# How do I send the sensor data to Hydra/PureData/ossia ?

1. Install [Chataigne](https://benjamin.kuperberg.fr/chataigne/en), a free/Libre cross platform modular interface that we will use to receive data from the Cajita Abierta.

2. Download the example : [gimnasiodearte.noisette](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/Chataigne/gimnasiodearte.noisette). Open the content in a file editor and save it as 'gimnasiodearte.noisette' if needed.

3. Open Chataigne and open the example.

4. Click on the osc object, this will bring up the inspector on the right.  Ensure that the incoming and sending arrows are enabled. ![chataigne osc]
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/chataigne_osc.png" width="50%" height="50%">

5. Set the port number to send UDP to the software of your choice (Hydra, puredata, ossia, etc) ![chataigne set UDP port]
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/chataigne_inspector.png" width="50%" height="50%">



6.1 In Hydra : https://github.com/ojack/hydra-osc

6.2 In PureData : (WIP) receive messages on the specified port

6.3 In ossia score, set your osc module to receive on the specified port

