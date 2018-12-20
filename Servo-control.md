# Overview

A servo is a motor with feedback to know his exact position. That means than we can send the position in degrees and it remains in this position fixed, although we try to move it. Servos can't rotate 360° without modifications, usually between 0 and 120°. Servos have 3 wires, Vcc, GND and data, and use PPT communication. With arduino servo library, analogWrite with 9 and 10 pins on the arduino uno are disabled, or 11 and 12 on the mega. One more thing. Let some time to the servo to arrive his position.

# Schematics
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/servo.png)

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/Servo/Servo.ino)
