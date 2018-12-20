# Overview
With a Bluetooth module, we can send messages like with the computer but wireless. In fact, it uses serial protocol too, and need RX and TX pins. But arduino has only one serial port, and can't be connected to two devices at the same time, unless we use a virtual serial port with SoftwareSerial, in any pin.

There are different BT modules: slaves only, slave and master, low power energy (BLE), needed for Apple devices... we are going to use a HC-06 and the app “Arduino bluetooth controller” to pair the phone with the BT, after the code upload.

# [Code](https://github.com/JaledMC/Learning-arduino/blob/master/code/bluetooth/bluetooth.ino)