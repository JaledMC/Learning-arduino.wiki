Circuito que hace parpadear el led. Los tiempos de encendido y apagado se pueden ajustar cambiando simplemente la cifra de los delays.  
El arduino normalmente funciona a 5 voltios, y cuando el pin encienda el led lo va a hacer a esa tensión. Los led rojos funcionan a unos 2 voltios, y se quemaría. Debemos poner una resistencia de al menos 220 ohmios o más.  

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/blink.png)  

//el setup funciona una única vez al principio del programa o reiniciarse el arduino. Sirve //para configurar la funcion de los pines generalmente.   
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