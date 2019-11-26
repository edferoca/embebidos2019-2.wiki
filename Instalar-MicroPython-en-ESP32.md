Esta guia ofrecerá una manera alternativa para instalar Micropython en caso de que el metodo sugerido por la misma pagina de MicroPython (disponible en http://docs.micropython.org/en/latest/esp32/tutorial/intro.html), el cual está pensado para ejecutarse en sistemas operativos Linux y MacOS, no sea una opción aplicable en su caso. El presente utilizará la herramienta uPyCraft, la cual está disponible tambien en Windows. Dividiremos esta guia en 3 partes
* Paso 1. Descargar Herramientas 
* Paso 2. Cargar Firmware
* Paso 3. Probar Micropython
## Paso 1. Descargar Herramientas 
Necesitaremos contar con Python y uPyCraft, una guia de isntalación de los mismos está disponible en https://randomnerdtutorials.com/install-upycraft-ide-windows-pc-instructions/ . Si ya cuenta con Python, puede instalar uPyCraft [Aqui](https://randomnerdtutorials.com/uPyCraftWindows). Deberá tener un icono como este:
![](https://i1.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/5-Open-uPyCraft-IDE.png?w=764&ssl=1)

Aparte se debe descargar la versión más resiente del firmware Micropython [Aqui](https://micropython.org/download#esp32). Este es el archivo .bin que se cargará en el ESP32
![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/micropython-firmware-download-esp32-1.png?w=791&ssl=1)
## Paso 2. Cargar Firmware
Una vez abierto uPyCraft y conectado el Esp32 al computador, ir a **Tools**>**Serial** y elegir el puerto al que está conectado el ESP32
![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/uPyCraft-IDE-Select-Serial-Port-COM5.png?w=692&ssl=1)

Acto seguido se abrirá una ventana en la cual se deben configurar las siguientes opciones:
* board: **esp32**
* burn_addr:**0x1000**
* erase_flash: **yes**
* com: **COMX**(in este caso COM5)
* Firmware: Seleccione "**Users**" y elija el archivo **ESP32.bin**

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/flash-firmware-esp32-prepare.png?w=691&ssl=1)

Teniendo las opciones configuradas, precione el botón **BOOT** en el ESP32 y haga click en el botón **OK**

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/07/boot-button.jpg?w=750&ssl=1)
![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/OK-update-firmware-esp32.png?w=452&ssl=1)
Una vez el proceso **EraseFlash** comience puede soltar el botón **BOOT**. Despues de unos segundos el Firmware se habrá cargado en el ESP32 

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2018/10/esp8266-firmware-flashing-message.png?w=602&ssl=1)

## Paso 3. Probar Micropython
Al conectar y desconectar de nuevo el ESP32 con uPyCraft abierto aparecerá el siguiente indicador 
