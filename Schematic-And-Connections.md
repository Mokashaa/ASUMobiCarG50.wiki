![](https://user-images.githubusercontent.com/26751999/38145885-c714b730-344b-11e8-86f5-63a8848ea588.jpg)

* The Arduino sends a HIGH/LOW signal to the motor driver, then the motor driver sends this signal to the specified motors.
* The Enable pins in the motor driver are analog pins; they specify the speed of the motors (0-255).
* The bluetooth module is connected through Tx and Rx pins, the whole car is controlled through a simple application made on mit app inventor, the application sends a character to the bluetooth module, then the bluetooth module passes it on to the arduino.
