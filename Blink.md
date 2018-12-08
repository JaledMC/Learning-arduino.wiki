Blinking circuit. Both delays are important, unless you have superhero eyes to detect fast switch. Change their values to  adjust on/off times.

Arduino pins use 5V, while leds usually work with 1.7 ~ 2 V at 20 mAh. We should use a resistor to protect our component. Typical values go from 220 to 330 ohm, but you can use the formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=R&space;=&space;V&space;/&space;I" target="_blank"><img src="https://latex.codecogs.com/gif.latex?R&space;=&space;V&space;/&space;I" title="R = V / I" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=150&space;\Omega&space;=&space;(5&space;-&space;2)&space;V&space;/&space;0.02&space;A" target="_blank"><img src="https://latex.codecogs.com/gif.latex?150&space;\Omega&space;=&space;(5&space;-&space;2)&space;V&space;/&space;0.02&space;A" title="150 \Omega = (5 - 2) V / 0.02 A" /></a>

![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/blink.png)  

//the setup works only one time at the beginning of the program, at startup, usually for pin configurations.  
void setup() {           	   
  // configuramos el pin 13 como salida (OUTPUT), con la   
  pinMode(13, OUTPUT);	   
}  
//la funcion loop se ejecuta una y otra vez mientras este encendido el arduino  
void loop() {  
  digitalWrite(13, HIGH);   // digitalWrite con HIGH activa el pin 2, encendiendo el led.  
  delay(1000);           	// esperamos 1 segundo con el led encendido. El arduino se bloquea  
  digitalWrite(13, LOW);	// digitalWrite con LOW desactiva el pin 2, apagando el led.  
  delay(1000);           	// esperamos 1 segundo con el led encendido. El arduino se bloquea  
}  

Se puede utilizar una variable para llamar al pin 2 como queramos, durante el resto del programa.   Esto ayuda a entender y leer mejor el código. Ejemplo:  
int led = 13;  // en este caso declaramos la variable como int (entero), porque 13 es un   
 // numero entero. Si hubiera sido 13.8, por ejemplo, tendria que ser “float led=13.8”.  
void setup() {           	   
  pinMode(led, OUTPUT);	   
}  
void loop() {  
  digitalWrite(led, HIGH);     
……….  