Vamos a leer el valor de un sensor analógico con la función analogRead, y ver su valor en pantalla. El valor que puede leer un arduino en este tipo de sensores va desde 0 a 1023, y debe conectarse a los pines que tienen una A (A0, A1, A2...).
La otra parte importante del código es mostrar esos datos por pantalla. Arduino se los tiene que mandar al ordenador por comunicación serial para ser representados.
  
![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/analog_read.png)
  
void setup() {
  //fijamos la comunicación en 9600 bits por segundo. Se pueden poner otras velocidades:  //300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 38400, 57600, o 115200, pero //es importante que el ordenador y el arduino vayan siempre a la misma velocidad, o no se //entenderan (fallo tipico con impresoras)
  
  Serial.begin(9600);  
}  
  
void loop() {  
  // leemos el valor analogico en el pin A0, y la guardamos en una variable tipo int:  
  int valorSensor = analogRead(A0);  
  // Vemos en pantalla el valor del sensor con la funcion serial.println  
  Serial.println(valorSensor );  
  delay(10);    	// esperamos un tiempo hasta la siguiente lectura  
}  
  
Para ver los valores en pantalla, pulsamos en la lupa de la esquina superior derecha. También podemos verlos en modo gráfica, al seleccionar 