This is the most important part of the whole build. It does three things:
* provides your Arduino & Bluetooth with power
* controls motor
* controls servo

To power your Arduino you have three options:

1. power it through USB
2. power it through unregulated voltage 6-30V (pin 30, labeled as vin)
3. power it through regulated voltage 5V (pin 27, labeled as +5V)

Since we want this build to be standalone & as lightweight as possible (Lego Technic motors are not really powerful..) option one is a bad idea. Option two is better, but since we already have a regulated voltage supplied by the Motor Driver option three seems to be the best.
**Always remember about connecting ground (GND)!**

In order for this to work we need to connect +9V to Motor Shield +12V and obviously GND to GND. L298N drivers(or at least this one) can accept voltage inputs of 7-35V so don't worry when connecting +9V to "+12V". 

Before we continue I need to explain the Lego Power Connector. It looks like this:

![](https://scuttlebots.files.wordpress.com/2014/03/wirelabels.jpg)

As you can see we have 4 wires - GND, C1, C2, 9V. GND and +9V always remain as such regardless of the setting on the Battery Pack. However C1 and C2 are either +9V (C1) and GND (C2) or the other way round. This is very clever design as it accommodates various needs. I learned about this from [here](http://scuttlebots.com/2014/03/02/lego-pf-hacking-wiring/).

In order to control motor & servo we need to connect them to the motor driver. Wiring will be explained later.

What I want to explain now is how it works. Simply put we are going to use 3 pins from our Arduino to control each thing. 
One of them controls the speed (in case of motor) and the angle (in case of servo). On the motor driver it is labeled as ENA or ENB (depending on which side we're using - there's no difference between them). To do this we are going to use PWM. 

PWM stands for [Pulse Width Modulation](https://en.wikipedia.org/wiki/Pulse-width_modulation). It sounds complicated, but is really not. We are going to send signal 1 for some time and 0 for some time and repeat. Depending on how long we are sending "1" and how long we are sending "0" we are changing the **duty cycle**. Duty cycle 50% means we are sending 1 for X milliseconds and 0 for another X milliseconds. I.e. 1 for 5ms and 0 for another 5ms. X drives another important parameter of PWM - frequency. The lower the X the bigger the frequency. If X = 5ms then our whole cycle takes 10ms which is 1/100 of a second. This means that frequency is 100Hz.

Arduino can handle PWM natively on some pins, but setting the right frequency is a little bit complicated. Since PWM is "just" setting ones and zeroes on a PIN for a given amount of time we are going to use a special library (PWM.h) that handles this very well and lets us have more control over the frequency. For the engine we do not really care about the frequency so we'll stick to the default analogWrite. The servo requires exactly 1150 Hz and that's why we need the library. 

The other two pins (remember we were talking about 3 pins?) are much simpler. They control the direction for the motor and the servo. We have four of them (two pairs) - IN1 & IN2 for the Motor and IN3 & IN4 for Servo.

It goes like this:
* 0 & 0 - power off
* 1 & 0 - "forward" (or left)
* 0 & 1 - "reverse" (or right)
* 1 & 1 - not sure

The terms forward, reverse, left, right are stipulated. The exact meaning is dependent also on the wiring and point of reference.
