Con el módulo bluetooth podemos enviar mensajes al igual que hacemos a la pantalla del ordenador, pero de forma inalámbrica. De hecho, la comunicación es el mismo protocolo que la anterior, serial. Esta comunicación necesita dos pines, Rx (el que lee datos) y Tx (el que manda datos). Por tanto, el lector Rx de un dispositivo (arduino), debe estar conectado al escritor Tx el otro (bluetooth), y viceversa. También, por supuesto, serán necesarios los pines de alimentación para que funcione el módulo.
Hay distintos tipos de módulos bluetooth, entre ellos, maestros, capaces de tomar la decisión de enviar y recibir información, esclavos (que deben esperar a que el maestro les diga cuál de las dos tareas deben realizar), y en función de tecnologías, también existen los BLE, de bajo consumo, necesarios si queréis emparejarlo a cualquier dispositivo de Apple.
Una vez conectado el módulo bluetooth, y cargado el programa, debemos emparejar este con nuestro móvil, mediante alguna aplicación. 
En este ejemplo, utilizamos un módulo esclavo HC-06 para leer los datos que enviamos desde el móvil y mostrarlos en pantalla, y viceversa. Hemos utilizado la aplicación “Arduino bluetooth controller”. 

#include <SoftwareSerial.h>   // Incluimos la librería  SoftwareSerial  
SoftwareSerial BT(10,11);	// Definimos los pines RX y TX del Arduino conectados al Bluetooth
 
void setup()
{
  BT.begin(9600);   	// Inicializamos el puerto serie BT que hemos creado
  Serial.begin(9600);   // Inicializamos  el puerto serie  
}
 
void loop()
{
  if(BT.available())	// Si llega un dato por el puerto BT se envía al monitor serial
  {
	Serial.write(BT.read());
  }
 
  if(Serial.available())  // Si llega un dato por el monitor serial se envía al puerto BT
  {
 	BT.write(Serial.read());
  }
}