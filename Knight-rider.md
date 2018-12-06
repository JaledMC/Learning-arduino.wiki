![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/knight_rider.png)  

Circuito de secuencias de luces. En este caso, imita al coche fantástico Como antes, cada led debe llevar su resistencia, y los tiempos pueden ajustarse en los delays. Se necesita una protoboard por el mayor número de conexiones.  

void setup() {           	 
  // configuramos los pines como salidas  
  pinMode(2, OUTPUT);	   
  pinMode(3, OUTPUT);	 
  pinMode(4, OUTPUT);	 
  pinMode(5, OUTPUT);	 
}  

//primero vamos encendiendo todos, uno a uno, y terminamos apagando, el último led //encendido se apagará el primero  


void loop() {  
  digitalWrite(13, HIGH);   // encendemos  
  delay(1000);           	// esperamos  
  digitalWrite(13, HIGH);   // encendemos  
  delay(1000);           	// esperamos  
  digitalWrite(13, HIGH);   // encendemos  
  delay(1000);           	// esperamos  
  digitalWrite(13, HIGH);   // encendemos  
  delay(1000);           	// esperamos  
//Ahora empezamos a apagar los leds  
  digitalWrite(5, LOW);	// apagamos  
  delay(1000);           	// esperamos  
  digitalWrite(4, LOW);	// apagamos  
  delay(1000);           	// esperamos  
  digitalWrite(3, LOW);	// apagamos  
  delay(1000);           	// esperamos  
  digitalWrite(2, LOW);	// apagamos  
  delay(1000);           	// esperamos  
}  