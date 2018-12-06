Es bastante probable que utilicemos motores para mover el robot, ya que son baratos y fáciles de adquirir.
Una placa arduino tiene capacidad de sobra para procesar las órdenes que necesita un motor… lo que le falta es fuerza. Sus pines no echan la suficiente energía para poder mover estos aparatos. Por ello, necesitamos un “esclavo” que repita las órdenes con suficiente fuerza. Para ello, es necesario un puente en H.
El orden de los pines dependen de la place, pero siempre tienen un positivo y negativo (Vcc y GND), para alimentarla, y dos pines para cada motor, que conectaremos a los pines de órdenes del arduino.

![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/hbridge.png)

Para que un motor se mueve habrá que darle órdenes a sus dos pines, que suele ser que uno se apague y otro se encienda, para girar en una dirección, o al revés si queremos girar en la otra.
  
void setup()  
{  
  pinMode(4, OUTPUT);  
  pinMode(5, OUTPUT);  
  delay(2000);  
}  
void loop()  
{  
   digitalWrite(4, HIGH);  
   digitalWrite(5, LOW);  
   delay(2000);  
   digitalWrite(4, LOW);  
   digitalWrite(5, HIGH);  
   delay(500);  
}  

| A    | B    | MOTOR        |
|------|------|--------------|
| LOW  | LOW  | STOP         |
| HIGH | LOW  | FORWARD      |
| LOW  | HIGH | REVERSE      |
| HIGH | HIGH | DINAMIC STOP |