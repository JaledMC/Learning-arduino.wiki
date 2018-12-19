# Overview
A typical way to move a robot is using motors. But arduino can't supply the energy through his pins to move activate component. We need an H bridge that replicate the arduino orders with only two pins, which combination can rotate the motors in any direction.  

| A    | B    | MOTOR        |
|------|------|--------------|
| LOW  | LOW  | STOP         |
| HIGH | LOW  | FORWARD      |
| LOW  | HIGH | REVERSE      |
| HIGH | HIGH | DINAMIC STOP |

# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/hbridge.png)

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/motors/motors.ino)