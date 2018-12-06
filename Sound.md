Conectando un piezo pasivo o un altavoz, podemos podemos producir las notas y frecuencias que deseamos. Utilizamos la función tone(pin, frecuencia, duration), en la cual, como se ve, hay que introducir el pin al que está conectado el piezo, la frecuencia de la nota (en hertzios), y la duración. Esta función no requiere declarar el pinMode.
Se puede utilizar tone sin especificar la duración, pero habrá que usar “noTone()” para apagar el pitido.  

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/buzzer.png)  

En caso de usar un altavoz, hay que tener dos cosas en cuenta. Los altavoces suelen tener 8 o 4 ohmios de resistencia. Si conectamos el pin del arduino, que va a 5 voltios, pasará demasiada corriente, y se fundirá el pin. Debemos poner una resistencia para protegerlo, como hicimos con el led. La segunda es que dependiendo del tamaño del altavoz, necesitará más o menos potencia. Para que suene con buen volumen, quizás es necesario utilizar un transistor o un amplificador.  
 
![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/speaker.png)  

void setup()  
{  
}  
void loop()  
{  
  tone(11,440,500);  
  delay(500);  
  tone(11,440,500);  
  delay(500);  
  tone(11,440,500);  
  delay(500);    
  tone(11,349,350);    
  delay(350);  
  tone(11,523,150);  
  delay(150);  
  tone(11,440,500);  
  delay(500);  
  tone(11,349,350);  
  delay(150);  
  }  