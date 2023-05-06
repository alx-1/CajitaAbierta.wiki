## Sending data to ossia via chataigne

1. Click on the osc object. Enter the port you will be receiving the data from chataigne on.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/ossia_osc_config.png" width="50%" height="50%">

2. Right-click on the object on the left and select 'learn' you will see the osc message.
<img src="https://github.com/alx-1/CajitaAbierta/blob/main/media/images/ossia_osc_learn.png" width="50%" height="50%">

3. Click on the message you want to monitor. 
<video src="https://youtu.be/M-UGgRgDBiI">Monitoring the data in ossia</video>[Monitoring data into ossia](https://youtu.be/M-UGgRgDBiI)

EN

*workaround* You'll need to open ossia only once you have data coming into chataigne.  This is because ossia doesn't accept osc data on the port used for it's advertized mDNS configuration, this might change in the future but for the moment, start ossia afterwards because the Cajita Abierta will try to send to it and not to chataigne.

ES 

Es importante recuerdar de abrir ossia _después​_ del discubrimento del servidor mDNS en chataigne. Si no, la cajita va a connectarse a ossia para enviar datos pero su puerto de config de mDNS no puede recibir datos.  Creo que va a cambiar pero ya es la solución.
Abrir chataigne (gimnasiodearte.noisette) Eligir el puerto que quieres en la salida. Necesito ser el mismo que la del entrada OSC de ossia.
Abrir la cajita 
Abrir ossia [Ossia test ](https://github.com/alx-1/CajitaAbierta/blob/main/software/examples/ossia/chataigne_ossia.score)

