Para que la Raspberry funcione como un servidor web es necesario instalar tres paquetes:
* Apache como Servidor Web
* PHP como lenguaje de programación
* MySQL para gestionar las bases de datos

Lo primero que se hace es acceder a la raspberry desde una terminal en el computador. Luego se actualizan los repositorios y programas en la raspberry usando las siguentes líneas de código:

`sudo apt-get update`

`sudo apt-get upgrade`

A continuación se instala apache:

`sudo apt-get install apache2`

Se instala PHP:

`sudo apt-get install php7.0 libapache2-mod-php7.0`

Se reinicia la Raspberry:

`sudo reboot`

Cuando la Raspberry enciende, se instala MySQL:

`sudo apt-get install mysql-server mysql-client php5-mysql`

Y luego phpMyAdmin:

`sudo apt-get install php5-mysql phpmyadmin`

Cuando la instalación terminó se modifica el siguiente fichero:

`sudo nano /etc/apache2/apache2.conf`

y se incluye al final la siguiente linea de texto:

`Include /etc/phpmyadmin/apache.conf`
