Con unos botones y un piezo podemos construir un piano. Cada botón puede ser una nota. Podemos añadir más notas pulsando combinaciones de 2 o más botones.  

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/piano.png)
  
En este caso, los pines conectados a los botones deben ser configurados como  entradas con pinMode.  
Se puede ajustar el tiempo que suena la nota con el duration del tone y el delay  
void setup()  
{  
  //configuramos los pines de los botones como entradas  
  pinMode(2,INPUT);  
  pinMode(3,INPUT);  
}  

void loop()  
{  
	//si esta pulsado el boton 2 y el 3 no  
	if ((digitalRead(2) == HIGH) && (digitalRead(3) == LOW)) {  
  	tone(9,261,100);  
  	delay(100);  
            //si esta pulsado el boton 3 y el 2 no  
 	}else if ((digitalRead(2) == LOW) && (digitalRead(3) == HIGH)) {  
  	tone(9,440,100);  
  	delay(100);  
	//si estan pulsados ambos botones  
 	}else if ((digitalRead(2) == HIGH) && (digitalRead(3) == HIGH)) {  
  	tone(9,494,100);  
  	delay(100);  
 	}  
}  