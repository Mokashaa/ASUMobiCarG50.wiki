![](https://user-images.githubusercontent.com/26751999/38145885-c714b730-344b-11e8-86f5-63a8848ea588.jpg)

* The Arduino sends a HIGH/LOW signal to the motor driver, then the motor driver sends this signal to the specified motors.
* The Enable pins in the motor driver are analog pins; they specify the speed of the motors (0-255).
* The bluetooth module is connected through Tx and Rx pins, the whole car is controlled through a simple application made on mit app inventor, the application sends a character to the bluetooth module, then the bluetooth module passes it on to the arduino.

* The code is divided into functions:
1. Forward
2. Backward
3. Left (Sharp angle); by stopping the left motors and moving the right motors
4. Right (Sharp angle); by stopping the right motors and moving the left motors
5. Forward Left; by making the right motors faster than the left motors
6. Forward Right; by making the left motors faster than the right motors

* The obstacle avoiding technique is simple; if the ultrasonic sensor detects an obstacle on a distance less than 25 cm then the car would move backward and stop to receive a new order, this is done by a simple 'if condition' that checks the distance read by the sensor