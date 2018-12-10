# Schematic
![](https://github.com/JaledMC/Learning-arduino/blob/master/images/wiki_images/piano.png)

# Overview
We can make a piano with a few buttons and a piezo. Each button can be a note, but we can obtain more notes pushing 2 or more buttons combinations. This doesn't mean we can make chords or polyphonic sounds. 

Note time can be adjusted with a third parameter in milliseconds, but remember to use a delay just after tone function with same value. If not, we only can hear last note.

In this circuit, pull-down resistors are used. But enable pull resistors of pins is a better way.

# [Code](https://github.com/JaledMC/Learning-arduino/edit/master/code/Piano/Piano.ino)