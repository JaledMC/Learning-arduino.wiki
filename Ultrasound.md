# Overview

We can find ultrasonic sensors in many applications, like radars, and they measure the distance from the object in from of them. To do that, they emit sounds like a bat, and and wait for the echo. If we calculate the time from the shot to the echo return, and the speed of the sound, we can obtain the distance.
To use the sensor, supply the VCC and GND pins, and connect the ECHO like an arduino input, and the trigger like an output.

Remember:
* This sensors have very low angle of vision, like 30 degrees
* The sensor has a minimal and maximum distance (3 to 300 cm).
* They work better with flat surfaces. Angled objects reflects the wave to other directions.

# Schematic
![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/ultrasound.png)

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/ultrasound/ultrasound.ino)