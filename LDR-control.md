Proyecto muy habitual en domótica, con el cual encendemos unas luces cuando haya demasiada oscuridad. Está la detectamos con los sensores de luz conocidos como fotorresistencias, un tipo de sensor que disminuye su resistencia al paso de la electricidad  cuanta mayor luz haya. Para que esto lo pueda medir bien el arduino, debe ir acompañada de una resistencia, en un montaje conocido como “divisor de tensión”.

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/ldr.png)

Hay que tener en cuenta que la fotorresistencia es un sensor de baja precisión, midiendo más la luz ambiente que la luz de puntos precisos, además de presentar bastantes diferencias de medida entre unas y otras. Esto, que suele ocurrir con muchos sensores, obliga a la CALIBRACIÓN de los mismo.
Para decidir cuando debemos apagar o no la luz usamos la función “if” (si...), y con ella comparamos la medida que da el sensor con un nivel que consideremos adecuado (aquí se ha usado 500 como ejemplo).  No tiene porque haber solo dos niveles de disparo, pudiéndose colocar todos los que se necesiten, para multitud de leds. También se pueden usar salidas analógicas, de forma que podemos incrementar la iluminación del led conforme hay más oscuridad.

int luz=0; //variable donde guardamos el nivel de luz  
void setup()  
{  
  pinMode(5,OUTPUT); 		//configuramos las salidas de los leds  
  pinMode(6,OUTPUT);  
}  
void loop()  
{  
  luz=analogRead(A0); 		//medimos el sensor y lo guardamos en la variable  
  if (luz < 500) {   			//si el sensor mide mas de 500, apagamos luces  
digitalWrite(5,LOW);  
	digitalWrite(6,LOW);  
   }  
else {					//en caso de no llegar a 500, encendemos luces  
	digitalWrite(5,HIGH);  
	digitalWrite(6,HIGH);  
   }  
}