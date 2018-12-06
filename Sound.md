Conectando un piezo pasivo o un altavoz, podemos podemos producir las notas y frecuencias que deseamos. Utilizamos la función tone(pin, frecuencia, duration), en la cual, como se ve, hay que introducir el pin al que está conectado el piezo, la frecuencia de la nota (en hertzios), y la duración. Esta función no requiere declarar el pinMode.
Se puede utilizar tone sin especificar la duración, pero habrá que usar “noTone()” para apagar el pitido.  

![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/buzzer.png)  

En caso de usar un altavoz, hay que tener dos cosas en cuenta. Los altavoces suelen tener 8 o 4 ohmios de resistencia. Si conectamos el pin del arduino, que va a 5 voltios, pasará demasiada corriente, y se fundirá el pin. Debemos poner una resistencia para protegerlo, como hicimos con el led. La segunda es que dependiendo del tamaño del altavoz, necesitará más o menos potencia. Para que suene con buen volumen, quizás es necesario utilizar un transistor o un amplificador.  
 
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/speaker.png)  

| Note | 0      | 1      | 2      | 3      | 4      | 5      | 6      | 7      | 8      | 9      |
|------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| C    | 16.352 | 32.703 | 65.406 | 130.81 | 261.63 | 523.25 | 1046.5 | 2093   | 4186   | 8372   |
| D    | 18.354 | 36.708 | 73.416 | 146.83 | 293.66 | 587.33 | 1174.7 | 2349.3 | 4698.6 | 9397.3 |
| E    | 20.602 | 41.203 | 82.407 | 164.81 | 329.63 | 659.26 | 1318.5 | 2637   | 5274   | 10548  |
| F    | 21.827 | 43.654 | 87.307 | 174.61 | 349.23 | 698.46 | 1396.9 | 2793.8 | 5587.7 | 11175  |
| G    | 24.5   | 48.999 | 97.999 | 196    | 392    | 783.99 | 1568   | 3136   | 6271.9 | 12544  |
| A    | 27.5   | 55     | 110    | 220    | 440    | 880    | 1760   | 3520   | 7040   | 14080  |
| B    | 30.868 | 61.735 | 123.47 | 246.94 | 493.88 | 987.77 | 1975.5 | 3951.1 | 7902.1 | 15804  |