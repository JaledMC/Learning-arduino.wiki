Vamos a empezar con los movimientos. Vamos a usar un servo, que es un tipo de motor que tiene circuito en su interior para controlar  en toda momento la posición en la que está de manera precisa. Esto significa que podemos mandar (en grados) la posición deseada, y se situará en ella, de forma fija y resistente. Si hacemos suficiente fuerza con la mano hasta moverlo de su posición, en cuanto lo soltemos volverá a la posición que le habíamos fijado. Bastante obediente.
Todos los servos tienen 3 cables: positivo, negativo, y señal. Casi nunca pueden dar vueltas completas, girando normalmente entre 0 y 120 grados (otros modelos llegan hasta 180). Cuando la librería servo está cargada, las funciones analogWrite en los pines 9 y 10 en la placa Uno, o 11 y 12 en la mega, están desactivados

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/servo.png)


//para poder usar las funciones del servo, debemos llamar a su librería, copiando esta linea //de codigo de abajo, o “Sketch”, “Importar libreria”, “Servo”  
#include <Servo.h>  

Servo myservo;  // creamos un objeto de tipo servo. Ya explicaremos esto mas adelante  

void setup() {  
  myservo.attach(9);  //el servo”myservo” le conectamos al pin 9  
}  
  
void loop() {  
    myservo.write(0);              // le decimos al servo que vaya a la posicion 0  
    delay(15);                       //esperamos 15ms a que llegue  
    myservo.write(40);              // le decimos al servo que vaya a la posicion 40  
    delay(15);                       //esperamos 15ms a que llegue  
    myservo.write(90);              // le decimos al servo que vaya a la posicion 90  
    delay(15);                       //esperamos 15ms a que llegue  
    myservo.write(120);              // le decimos al servo que vaya a la posicion 120  
    delay(15);                       //esperamos 15ms a que llegue  
  }  