Todos hemos oído alguna vez que si apagamos y encendemos las bombillas de forma intermitente estas se pueden fundir. Si es cierto que en general deberíamos evitar este funcionamiento con muchos aparatos, para evitar consumos mayores y averías. En el caso anterior, si el valor de la luz era cercano a 500, los leds se apagarían y encenderían de forma intermitente. Por ello utilizamos dos niveles de disparo (ventana). De esta forma, para cambiar el estado de los leds, el valor de la luz debe atravesar dos niveles, no uno solo, que estando suficientemente separados, evitan los parpadeos. 
  
  
![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/ldr.png)
  
  
int luz=0; //variable donde guardamos el nivel de luz  
void setup()  
{  
  pinMode(5,OUTPUT); 		//configuramos las salidas de los leds  
  pinMode(6,OUTPUT);  
}  
void loop()  
{  
  luz=analogRead(A0); 		//medimos el sensor y lo guardamos en la variable  
  if (luz > 500) {   			//si el sensor mide mas de 500, apagamos luces  
digitalWrite(5,LOW);   
	digitalWrite(6,LOW);  
   }  
if (luz < 300) {	  				//en caso de caer de 300, encendemos  
	digitalWrite(5,HIGH);  
	digitalWrite(6,HIGH);  
   }  
}  