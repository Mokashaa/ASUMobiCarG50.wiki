![](https://user-images.githubusercontent.com/26751999/42247679-2629bfce-7f22-11e8-9265-51a9435e3441.jpg)
 
### We used the photo interrupter in this phase to detect the number of pulses needed for a certain **distance** or **angle**.

***
 
### **First** , we implemented a function to count the number of pulses of the sensor, then we implemented Four functions:

***

 
### Forward/Backward Distance:

### The function calculates the number of pulses needed by a simple calculation:
_Pulses needed = Distance needed * 0.9794 * 2_
### The number 0.9794 is the number of pulses per distance of one revolution in centimeters : 40 Pulse/Distance.
### After calculating the needed number of pulses, we enter a while loop that continuously reads the output of the encoder, and goes Forward/Backward, until the number of pulses needed equals the reading of the encoder, the car stops.
 
***

### Right/Left Angle:

### 
