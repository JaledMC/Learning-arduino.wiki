# Overview

Typical domotic project,than turns on led when light decreases, with a photoresistor (LDR), a sensor which changes is resistor value in that case. To measure is value with the analogRead we need another resistor to make a voltage divider with both components.

LDRs are low precision sensors, and two of them don't give equal values for the same light. We adjust the trigger level in the `if` sentence. But, if the sensor returns a value near this trigger, fast switching happens. We can use more than one trigger level can be used, like in the code. This technique is called Schmitt trigger.

# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/ldr.png)

# [Code](https://github.com/JaledMC/Learning-arduino/edit/master/code/ldr_led/ldr_led.ino)


