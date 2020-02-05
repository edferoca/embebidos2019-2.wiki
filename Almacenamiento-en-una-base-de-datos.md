Para que las raspberry reciba y almacene la información de los sensores en una base de datos es necesario instalar otras herramientas, particularmente Node-RED y MQTT. Para esto nos conectamos a la Raspberry a través de una terminal tras asegurarnos que los respositorios de la raspberry esten actualizados ingresamos el siguiente código:

`bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)`

Este pedirá una confirmación, aceptamos escribiendo `YES` y la instalación de Node-RED comienza. Cuando el proceso haya terminado, se inicializa Node-RED:

`node-red-start`

Accedemos en nuestro navegador usando la direccion IP y el puerto 1880. Al ingresar nos sale la siguiente pantalla:

![Pantalla Inicio de Node-RED](https://github.com/edferoca/embebidos2019-2/blob/master/Node-RED_1.png)

Para que Node-RED inicie cada vez que se encienda la raspberry y no haya necesidad de inicializarlo desde una terminal, se una la siguiente linea de código:

`sudo systemctl enable nodered.service`

Luego, instalamos Mosquitto Broker:

`sudo apt install -y mosquitto mosquitto-clients`

Confirmamos la instalación y esperamos a que concluya. De forma similar a Node-RED se configura para que se inicialize en cada encendido:

`sudo systemctl enable mosquitto.service`
