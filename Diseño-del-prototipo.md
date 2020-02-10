## Diseño Del prototipo
Utilizando la licencia gratuita de estudiante que ofrece AutoCAD de su software Fusion360 se diseño las  cajas donde ira cada modulo del prototipo.
Se tuvo en cuenta que se componía de cuatro partes que necesitan una caja las cuales son
* SERVIDOR(RASPBERRY PI 3)
* ESTACIÓN CENTRAL(FPGA+ESP32)
* TRANSMILENIO(SENSORES+ARDUINO)
* ESTACIÓN DE TRANSMILENIO(TAG RFID)
### SERVIDOR
Para el Raspberry encontramos una caja que se podría utilizar en 
[Thingiverse](https://www.thingiverse.com/thing:2320678), esta caja nos permite proteger al servidor y estéticamente es mas presentable.

### ESTACIÓN CENTRAL
Para este modelo utilizamos Fusion 360, la idea era dejar espacio para los cables que van conectado al modulo de transmilenio y dejar una tapa para fácil acceso a la FPGA. Se hizo un modelo de la FPGA BlackICE para la parte de abajo de la caja, la tapa esta hecha para introducir la ESP32.
![](https://user-images.githubusercontent.com/55472659/74170187-872cf880-4bfa-11ea-90d9-74bf4686b537.png)
### TRANSMILENIO
Se diseño en Fusion360 a partir de una imagen, la idea era grabar detalles de las ventanas utilizando una desnivelado en la superficie de 0.2mm y 0.4mm para poder dejar el detalle de la ventana. Como había un cambio gradual en esta desnivelado no requería de soportes de ningún tipo las ventanas, luego se hizo el espacio suficiente para que el arduino pudiera estar adentro con jumpers conectados mientras la caja estaba cerrada. Se diseño un lugar donde se podría poner la celda de carga la cual es el sensor de peso del Transmilenio teniendo en cuenta sus dimensiones. Luego se hizo la tapa la cual es tipo slider con una tolerancia de 0.161mm con respecto a la entrada que le dejamos a la tapa. 
![](https://user-images.githubusercontent.com/55472659/74170189-872cf880-4bfa-11ea-8b82-cefc1d11d058.png)
Esto permite que pueda entrar con facilidad y evitamos problemas de que no pueda entrar por dilatación del plástico en el proceso de fabricación. 
![](https://user-images.githubusercontent.com/55472659/74170190-87c58f00-4bfa-11ea-9782-996b73620143.png)
### Estación de Transmilenio
Se diseño en fusion 360, la idea era simular una estación real y que sea posible poner un TAG RFID para que el Transmilenio cuando pase pueda leerlo simulando una parada en la estación y permitiendo tomar datos de tal manera que se sabe en que estación se encuentra el transmilenio
![](https://user-images.githubusercontent.com/55472659/74170185-86946200-4bfa-11ea-8e0d-01fbf8fb9a49.png)
