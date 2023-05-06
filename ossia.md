## Sending data to ossia via chataigne


**EN**

*This is a workaround* You'll need to open ossia only once you have data coming into chataigne.  This is because ossia doesn't accept osc data on the port used for it's advertized mDNS configuration. This might change in the future but for the moment, start ossia afterwards because the Cajita Abierta will try to send to it and not to chataigne that will act as the repeater for this to work.

The order of operation is : 

1. Open chataigne once you have configured it (gimnasiodearte.noisette). Make sure the sending port from chataigne is the same as the receiving one on ossia.

2. Turn on the Cajita Abierta, it will send data to chataigne via mDNS configuration

3. Open ossia [Ossia example ](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/ossia/chataigne_ossia.score)


**ES** 

Es importante recuerdar de abrir ossia _después​_ del discubrimento del servidor mDNS en chataigne. Si no, la cajita va a connectarse a ossia para enviar datos pero su puerto de config de mDNS no puede recibir datos.  Creo que va a cambiar pero ya es la solución.

1. Abrir chataigne (gimnasiodearte.noisette) Eligir el puerto que quieres en la salida. Necesito ser el mismo que la del entrada OSC de ossia.

2. Abrir la cajita
 
3. Abrir ossia [Ossia test ](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/ossia/chataigne_ossia.score)


4. Click on the osc object. Enter the port you will be receiving the data from chataigne on.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/ossia_osc_config.png" width="50%" height="50%">

5. Right-click on the object on the left and select 'learn' you will see the osc message.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/ossia_osc_learn.png" width="50%" height="50%">

6. Click on the message you want to monitor. 
[Monitoring data into ossia](https://youtu.be/M-UGgRgDBiI)

Send news of what you'll use it for in ossia :)

