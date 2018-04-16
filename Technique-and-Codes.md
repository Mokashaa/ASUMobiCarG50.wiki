# Line Follower Codes And Techniques
***

### A line follower is basically a robotic car which can follow black lines; our main goal is to implement a robot which can follow complex tracks accurately with high speed.
***

### we must take into our consideration:
* sharp angles
* T breaks
* X breaks
* gaps

### Basically, The technique is as follows:

by the use of 5 IR sensors, 3 IR Sensors at the front of the car and 2 IR Sensors slightly after them on the left and the right of the car.

The cases are as follows:

* L C R  L2 R2
* 0 0 1  X  X   :  Right
* 0 1 1  X  X   :  Right
* 0 0 0  1  0   :  Right
* 0 1 0  X  X   :  Forward
* 1 0 0  X  X   :  Left
* 1 1 0  X  X   :  Left
* 0 0 0  0  1   :  Left




