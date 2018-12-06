Podemos combinar las luces y los sonidos en la forma que queramos
  
  
![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/buz_leds.png)  
  
  
void setup() {           	  
  // configuramos los pines como salidas  
  pinMode(2, OUTPUT);	   
  pinMode(3, OUTPUT);	   	 
}  
void loop() {  
  digitalWrite(13, HIGH);   // encendemos  
  tone(11,523,1000);  
  delay(1000);           	// esperamos  
  digitalWrite(13, HIGH);   // encendemos  
  tone(11,440,150);  
  delay(1000);           	// esperamos   
  digitalWrite(13, HIGH);   // encendemos  
  tone(11349,150);  
  delay(1000);           	// esperamos  
  digitalWrite(13, HIGH);   // encendemos  
  tone(11,440,150);	  
  delay(1000);           	// esperamos  
}  