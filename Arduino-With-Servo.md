# Servo Motor (SG90)

Servo motors are devices that can rotate to a specific angle or position. They can be used to move robotic arms, steering wheels, camera gimbals, etc. Servo motors have three wires: power, ground and signal. The power wire is usually red and should be connected to the 5V pin on the Arduino board. The ground wire is usually black or brown and should be connected to a ground pin on the board. The signal wire is usually yellow or orange and should be connected to a PWM pin on the board.


A servo is generally composed of the following parts: case, shaft, gear system, potentiometer, DC motor, and embedded board.

It works like this:
* The microcontroller sends out PWM signals to the servo, and then the embedded board in the servo receives the signals through the signal pin and controls the motor inside to turn.
* As a result, the motor drives the gear system and then motivates the shaft after deceleration.
* The shaft and potentiometer of the servo are connected together.
* When the shaft rotates, it drives the potentiometer, so the potentiometer outputs a voltage signal to the embedded board.
* Then the board determines the direction and speed of rotation based on the current position, so it can stop exactly at the right position as defined and hold there.


![image](https://github.com/user-attachments/assets/67bbde3c-8d44-4484-93c1-5d949da151b9)

## Hardware components

* Arduino Uno R4 or R3 board * 1
* Servo Motor * 1
* Jumper Wires


![image](https://github.com/user-attachments/assets/3364a775-e703-4d4a-a30b-29a4b6929ab1)


***

## Code
### #include <Servo.h>

### Servo servo;             // Create a servo object

### void setup() {
###   servo.attach(11);
### }

### void loop() {
###   // scan from 0 to 180 degrees
###   for (int angle = 0; angle < 180; angle++) {
###     servo.write(angle);
###     delay(15);
###   }
###   // now scan back from 180 to 0 degrees
###   for (int angle = 180; angle > 0; angle--) {
###     servo.write(angle);
###     delay(15);
###   }
### }


***

## Code to rotate the Servo fixed number of times

### #include <Servo.h>

### Servo servo;             // Create a servo object

### void setup() {
###   servo.attach(11);

###   for(int i=0;i<10;i++)
###   {
###   // scan from 0 to 180 degrees
###   for (int angle = 0; angle < 180; angle++) {
###     servo.write(angle);
###     delay(5);
###   }
###   // now scan back from 180 to 0 degrees
###   for (int angle = 180; angle > 0; angle--) {
###     servo.write(angle);
###     delay(5);
###   }
###   }
### }

### void loop() {

### }