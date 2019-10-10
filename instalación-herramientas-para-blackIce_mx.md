instalación de herramientas para blackIceMx 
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
## Instalación de IceStorm y montar un ejemplo

## Nuestra primera prueba con la BlackIceMx

## Fuentes
* Descargar python : https://docs.aws.amazon.com/es_es/cli/latest/userguide/install-linux-python.html
* Descargar Xclip : https://blog.desdelinux.net/xclip-manipulando-el-portapapeles-desde-la-linea-de-comandos/
* IceSTudio: 
* instalar paquetes .Appimage : https://ubunlog.com/instalar-paquete-appimage-ubuntu/