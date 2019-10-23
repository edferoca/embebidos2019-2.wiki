Instalación de herramientas para blackIceMx 
==========================
A continuación usted encontrara una guiá básica para :
* [Instalación de icestudio y primer proyecto ](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Instalación-de-iceStudio-y-primer-proyecto)
* [Instalación de icestorm y montar un ejemplo](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Instalación-de-IceStorm-y-montar-un-ejemplo)
* [Nuestra primera prueba  con la BlackIceMx](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Nuestra-primera-prueba-con-la-BlackIceMx)
* [Fuentes](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Fuentes)


## Instalación de iceStudio y primer proyecto
### Instalación

Para comenzar con la instalación  revisaremos si cumplimos los requisitos necesarios para poder usar el IceStudio:
* _Python_:

 en nuestro computador presionaremos las teclas  _crtl+alt+t_ para abrir una ventana de terminal; tras esto escribiremos en el terminal.

  		
		
		$ Python --version
		
		
 esto con el fin de  ver que versión de python tenemos instalada; si  no aparece una versión de python, deberemos instalarla ejecutando el comando:

		
		$ sudo apt-get install python3

o
		
		$ sudo apt-get install python2.7

dependiendo de la versión que deseemos instalar , ambas son utiles.
 
* _Xclip_:

ahora para instalar Xclip  en la consola de comandos:
		
		$ sudo apt-get install xclip
* _IceStudio_:

para esto vamos a irnos a la pagina de [IceStudio](https://icestudio.io/) y hacemos click en el boton _DOWNLOAND_ nos aparecerá varias opciones de descarga, ya sea para diferentes sistemas operativos como  la versión estable o la mas actualizada (pero menos estable); se descargara la versión estable de linux.

![icestudio1](https://user-images.githubusercontent.com/47976279/66574437-daeae080-eb39-11e9-8a2c-29e159ab989f.png)

se descargara un archivo .appimage.

![icestudio2](https://user-images.githubusercontent.com/47976279/66574799-77ad7e00-eb3a-11e9-88c2-ea57a0d2a699.png)

Para abrir el archivo escribiremos las siguientes lineas de codigo en un terminal:
```	
		chmod a+x paquete.AppImage
		./paquete.AppImage
```
Donde "paquete" es el nombre del archivo .appimage que se descargo. se abrirá el programa de iceStudio (no tenderemos que repetir los pasos anteriores  para volverla a abrir en adelante solo buscarla
 en nuestras aplicaciones).

### Primeros pasos en IceStudio

Ya dentro de la aplicacion, es necesario especificar  la tarjeta que vamos a trabajar; lastimosamente IceStudio a la fecha (10/2019) no tiene driver para la BlackIceMX , asi que se realizara el procedimiento para la BlackIceII, pues es la mas similar y  los pasos no varian  con respecto a la BlackIceMX.

![icestudio3](https://user-images.githubusercontent.com/47976279/66575817-38802c80-eb3c-11e9-9eed-55f2195d6399.png)

1. en el menú de la parte superior seleccionamos la opción "seleccionar".
2. se despliega una pestaña y nos ubicaremos en la opción de "Placa".
3. escoger la placa BlackIce II haciendo clic sobre el nombre.

tras esto y si es la primera ves que se hace , en la parte inferior de la aplicación aparecerán unos cuadros avisando que se esta instalando todo lo necesario para usar la tarjeta; al final aparecerá el siguiente mensaje:

![icestudio4](https://user-images.githubusercontent.com/47976279/66576809-f526bd80-eb3d-11e9-8404-2b8f413da457.png)

IceStudio ya esta listo para ser usada. :1st_place_medal: 

Ahora se realizara un pequeño armado (prender un led ) para que se entiedna como funciona IceStudio y como se complementa con IceStorm [mas adelante](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Nuestra-primera-prueba-con-la-BlackIceMx).
 
Para ello usaremos las Herramientas  de IceStudio, en la parte superior de la aplicación :

![icestudio5](https://user-images.githubusercontent.com/47976279/66578965-a713b900-eb41-11e9-94c6-f61bb469ce06.png)

Escogeremos la opción de "básico", luego haremos clic en la opción salida que aparece en la pestaña que se desplegó.

![icestudio6](https://user-images.githubusercontent.com/47976279/66580025-5a30e200-eb43-11e9-8cea-6b0b5c875bd8.png)

Aparecerá una ventana donde nos pedirá ponerle un nombre a la salida en este caso se llamara "led".

![icestudio7](https://user-images.githubusercontent.com/47976279/66580052-661ca400-eb43-11e9-9299-6ca147b253c6.png)

Tras presionar **OK** se cerrara la ventana y aparecerá un componente el cual sera colocado sobre el área de trabajo haciendo clic.


![icestudio8](https://user-images.githubusercontent.com/47976279/66580088-72086600-eb43-11e9-904f-10cb7c591757.png)

La salida "led" se dejara activada (estado "1") por lo cual usaremos la opción "bit" , "1" lo que creara un bloque "bit" en "1"  que se ubicara en el área de trabajo

![icestudio9](https://user-images.githubusercontent.com/47976279/66580116-7d5b9180-eb43-11e9-9a7c-bc9d82431f42.png)

Ahora, pasando el ratón sobre la salida de cada caja y haciendo clic se puede crear una unión entre ambas; ademas en la caja de salida  se escogerá el puerto de salida (estos puertos son los mismos que están en físico en la BlackIceII, para la BlackIceMx es de la misma forma) para esto se usara el menú desplegable en la caja de salida.

![icestudio10](https://user-images.githubusercontent.com/47976279/66580919-c8c26f80-eb44-11e9-8bb4-9266ae7c7053.png)

Por ultimo en la opción de herramientas, se realizan los pasos de "verificar"(para saber si no hay errores), "sintetizar"(convertir a lenguaje maquina) y "cargar" (subir el archivo .bit a la fpga).

![icestudio11](https://user-images.githubusercontent.com/47976279/66581691-2d31fe80-eb46-11e9-8ad3-63f214b1145c.png)


**IMPORTANTE**: si estuvieran los drivers para la BlackIceMX en IceStudio, aquí ya acabaría todo y veríamos en la fpga el programa funcionando, ya que no es así, hay que realizar otros pasos [AQUI](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Nuestra-primera-prueba-con-la-BlackIceMx) mostrados.

## Instalación de IceStorm y montar un ejemplo
en esta sección se instalaran tres herramientas : IceStorm, Arachne-PNR y yosys; para esto necesitamos unos pre-requisitos. Abriremos una ventana de terminal y colocaremos el código

```	
		sudo apt-get install build-essential clang bison flex libreadline-dev gawk tcl-dev libffi-dev git mercurial graphviz xdot pkg-config python python3 libftdi-dev qt5-default python3-dev libboost-all-dev cmake libeigen3-dev
```

hora si se instalan las herramientas en una nueva terminal
* _IceStorm_
```	
		git clone https://github.com/cliffordwolf/icestorm.git icestorm
		cd icestorm
		make -j8
		sudo make install
```	

* _Arachne-pnr_
```	
		git clone https://github.com/cseed/arachne-pnr.git arachne-pnr
		cd arachne-pnr
		make -j8
		sudo make install
```	

* _Yosys_
```	
		git clone https://github.com/cliffordwolf/yosys.git yosys
		cd yosys
		make -j8
		sudo make install
```	
### Montar un ejemplo sobre la BlackIceMx

para esta parte vamos a implementar un ejemplo que ya esta armado; en una ventana de terminal en la ubicación donde queremos guardar el ejemplo colocaremos el siguiente código
```
		git clone https://github.com/folknology/IceCore.git	
```
Ahora en el terminal nos dirigiremos a la ubicación del ejemplo , en este caso prender un led
```
		cd IceCore/Examples/blink	
```

una vez dentro de la carpeta escribiremos ```make``` esto con el fin de sintetizar los archivos y generar un archivo bitstram .bit.

solo queda subir el archivo .bit a la BlackIceMX; para esto se usa  un nuevo terminal en el cual se colocara los siguientes comandos : 

```
		sudo bash
		usermod -a -G tty yourUserName
		usermod -a -G dialout yourUserName
		stty -F /dev/ttyACM0 raw -echo
		cat /dev/ttyACM0
```
donde yourUserName es el nombre de su usuario de pc

por ultimo en otro terminal insurreccionado a la ubicación del ejemplo

```
		cat chip.bin >/dev/ttyACM0
```

esperamos un momento  y podremos ver como ahora se prende solo el led rojo.

![BIMX1](https://user-images.githubusercontent.com/47976279/66587229-9f5b1100-eb4f-11e9-95e8-f58f2fea8944.png)
## Nuestra primera prueba con la BlackIceMX

el proceso que se realiza a continuación se hace debido a la inexistencia de drivers en IceStudio par ala BlackIceMX.

### de IceStudio a IceStorm

en el programa IceStudio con el proyecto que se realizo [anteriormente](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Instalación-de-iceStudio-y-primer-proyecto) se deben exportar dos archivos: el .v y el .pcf; para ello en la opción "Archivo" desplegamos la pestaña y en exportar damos clic a "Verilog" y a "PCF" para exportar a la carpeta que queramos .

![icestudio12](https://user-images.githubusercontent.com/47976279/66587570-48a20700-eb50-11e9-8354-f0da2ce677b1.png)

Antes de continuar, hay que copiar el archivo Makefile de los ejemplos para IceStorm en la carpeta de destino de exportación; usaremos el _Makefile_ de ejemplo para ayudarnos. En la carpeta destino debería haber:

![icestorm1](https://user-images.githubusercontent.com/47976279/66588371-ee09aa80-eb51-11e9-9c3f-fc2c7d2f98fa.png)

abrimos el archivo _Makefile_ y remplazamos los archivos.v y .pcf en el archivo, para el ejemplo debería quedar así: 

![Makefile](https://user-images.githubusercontent.com/47976279/66588717-b3544200-eb52-11e9-8a3d-59169a289050.png)

Solo falta cambiar el .PCF ya que esta armado para la BlackIceII [aqui](https://github.com/edferoca/embebidos2019-2/wiki/pines-de-la-BlackIceMX) puede ver y entender la organización de los pines de la BlackIceMX; por ahora solo remplazaremos el valor (marcado en blanco) por el numero **49** el cual pertenece a un led de la BlackIceMX

![Pcf1](https://user-images.githubusercontent.com/47976279/66589104-6d4bae00-eb53-11e9-92a8-43c46cf29a71.png)

**listo!!**  solo es hacer el ```make``` y subir el archivo como se hizo [anteriormente](https://github.com/edferoca/embebidos2019-2/wiki/instalación-herramientas-para-blackIce_mx#Nuestra-primera-prueba-con-la-BlackIceMx)


![BIMX2](https://user-images.githubusercontent.com/47976279/66589755-d67ff100-eb54-11e9-8877-dc309ee4fc9b.png)


## Fuentes
* Descargar python : https://docs.aws.amazon.com/es_es/cli/latest/userguide/install-linux-python.html
* Descargar Xclip : https://blog.desdelinux.net/xclip-manipulando-el-portapapeles-desde-la-linea-de-comandos/
* IceSTudio: https://icestudio.io
* instalar paquetes .Appimage : https://ubunlog.com/instalar-paquete-appimage-ubuntu/
* instalar de IceStorm y mas herramientas : https://github.com/folknology/IceCore/wiki/IceCore-Getting-Started