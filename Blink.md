# Overview

Blinking circuit. Both delays are important, unless you have superhero eyes to detect fast switch. Change their values to  adjust on/off times.

Arduino pins use 5V, while leds usually work with 1.7 ~ 2 V at 20 mAh. We should use a resistor to protect our component. Typical values go from 220 to 330 ohm, but you can use the formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=R&space;=&space;V&space;/&space;I" target="_blank"><img src="https://latex.codecogs.com/gif.latex?R&space;=&space;V&space;/&space;I" title="R = V / I" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=150&space;\Omega&space;=&space;(5&space;-&space;2)&space;V&space;/&space;0.02&space;A" target="_blank"><img src="https://latex.codecogs.com/gif.latex?150&space;\Omega&space;=&space;(5&space;-&space;2)&space;V&space;/&space;0.02&space;A" title="150 \Omega = (5 - 2) V / 0.02 A" /></a>

# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/blink.png)  

## [Code link](https://github.com/JaledMC/Learning-arduino/blob/master/code/blink/blink.ino)