# Overview
With a passive piezo or a speaker, notes for different frequencies can be made. We use tone function 
`tone(pin, frequency, duration)`  
with freq in hertz and duration in milliseconds.This function doesn't need any pinMode declaration. We can use tone with no duration parameter, but we must call at the end `noTone()`  
  
Speakers usually have 8 or 4 ohmns resistance. If we connect it with an arduino pin, at 5v, the current would be so high. We must use a resistor to protect the pin. And, if it's a big speaker, transistor must be use for amplification.
   
  
| Note | 0      | 1      | 2      | 3      | 4      | 5      | 6      | 7      | 8      | 9      |
|------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| C    | 16.352 | 32.703 | 65.406 | 130.81 | 261.63 | 523.25 | 1046.5 | 2093   | 4186   | 8372   |
| D    | 18.354 | 36.708 | 73.416 | 146.83 | 293.66 | 587.33 | 1174.7 | 2349.3 | 4698.6 | 9397.3 |
| E    | 20.602 | 41.203 | 82.407 | 164.81 | 329.63 | 659.26 | 1318.5 | 2637   | 5274   | 10548  |
| F    | 21.827 | 43.654 | 87.307 | 174.61 | 349.23 | 698.46 | 1396.9 | 2793.8 | 5587.7 | 11175  |
| G    | 24.5   | 48.999 | 97.999 | 196    | 392    | 783.99 | 1568   | 3136   | 6271.9 | 12544  |
| A    | 27.5   | 55     | 110    | 220    | 440    | 880    | 1760   | 3520   | 7040   | 14080  |
| B    | 30.868 | 61.735 | 123.47 | 246.94 | 493.88 | 987.77 | 1975.5 | 3951.1 | 7902.1 | 15804  |

# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/buzzer.png)  
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/speaker.png)

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/sound/sound.ino)
# [Ode of Joy](https://gist.github.com/spara/1832855)