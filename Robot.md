Los robots de dos ruedas son sencillos, baratos, y muy maniobrables, al poder realizar giros más cerrados que los de 4 ruedas. Para avanzar hacia adelante o hacia atrás, ambas ruedas tienen que avanzar en el mismo sentido. Para girar, ambas ruedas girarán en sentido opuesto.  

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/robot.png)
    
Como repetir tantas veces las órdenes de encender y apagar cada motor, a la hora de realizar unos simples movimientos, es tediosa, vamos a probar las funciones. Estas amigas nos ayudan a poner nombre a un conjunto de órdenes, de forma que cuando queramos que el arduino repita una tarea, no será necesario darle las órdenes de nuevo una por una, bastará con nombrar a la función para que lo entienda.  
 
void setup()  
{  
  pinMode(4, OUTPUT);  
  pinMode(5, OUTPUT);  
  pinMode(6, OUTPUT);  
  pinMode(7, OUTPUT);  
  delay(2000);  
}  
 
void loop()  
{  
    adelante();  
    delay(2000);  
    derecha();  
    delay(500);  
}  

void derecha() {  
   digitalWrite(4, HIGH);  
   digitalWrite(5, LOW);  
   digitalWrite(6, LOW);  
   digitalWrite(7, HIGH);  
}  
void izquierda() {  
   digitalWrite(4, LOW);  
   digitalWrite(5, HIGH);  
   digitalWrite(6, HIGH);  
   digitalWrite(7, LOW);  
}  
void adelante() {  
   digitalWrite(4, HIGH);  
   digitalWrite(5, LOW);  
   digitalWrite(6, HIGH);  
   digitalWrite(7, LOW);  
}  
void atras() {  
   digitalWrite(4, LOW);   
   digitalWrite(5, HIGH);  
   digitalWrite(6, LOW);  
   digitalWrite(7, HIGH);  
}  