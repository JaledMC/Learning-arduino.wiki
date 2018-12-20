# Overview
We can measure the position of a potentiometer and follow it with the servo. We can catch the potentiometer with analogRead, that return a value from 0 to 1023, while servo angle values go from 0 to 120. We have to use the mapping function to relate both values.

# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/servo_pot.png)

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/position_detector/position_detector.ino)