Podemos controlar el movimiento de un servo con un potenciómetro, haciendo que aquel gire proporcionalmente según giramos la rueda del sensor.

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/servo_pot.png)

Hay que tener en cuenta que los valores del  sensor van de 0 a 1023, mientras que el servo solo puede girar de 0 a 120 grados. Así que no podemos volcar directamente la posición de uno en el otro. Tenemos que establecer una proporción. La función mapping aplicar una regla de 3 entre ambas medidas.


//incluimos la libreria servo  
#include <Servo.h>  

Servo myservo;  // creamos un objeto de tipo servo.  
int pos;    // variable que guarda el valor del sensor para ser volcado en el servo  

void setup() {  
  myservo.attach(9);  //el servo”myservo” le conectamos al pin 9  
}  
  
void loop() {  
  int val = analogRead(0);            //leemos el valor del potenciometro, entre 0 y 1023  
  pos = map(val, 0, 1023, 0, 120);     // escalamos pos entre 0 y 120  
  myservo.write(pos);                  // damos la orden de movimiento al servo  
  delay(15);                           // esperamos a que llegue a la posicion ordenada  
}  