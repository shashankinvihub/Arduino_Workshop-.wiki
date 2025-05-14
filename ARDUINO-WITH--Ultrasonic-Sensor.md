# # 📡 Ultrasonic Sensor with Arduino (Distance Measurement)

## ✅ What it does:

The HC-SR04 sensor sends out ultrasonic waves and listens for their echo. Based on how long the echo takes to return, the Arduino calculates the distance to an object in centimeters.

## CODE

### #define TRIG_PIN 9  // Trigger pin
### #define ECHO_PIN 10 // Echo pin

### void setup() {
###   Serial.begin(9600);           // Start Serial Monitor
###   pinMode(TRIG_PIN, OUTPUT);    // Trig pin sends signal
###   pinMode(ECHO_PIN, INPUT);     // Echo pin receives signal
### }

### void loop() {
###   digitalWrite(TRIG_PIN, LOW);  // Make sure trigger is LOW
###   delayMicroseconds(2);         // Short delay

###   digitalWrite(TRIG_PIN, HIGH); // Send a 10µs HIGH pulse
###   delayMicroseconds(10);
###   digitalWrite(TRIG_PIN, LOW);  // End the pulse

###   long duration = pulseIn(ECHO_PIN, HIGH); // Measure echo duration
###   float distance = duration * 0.0343 / 2;  // Convert time to distance (cm)

###   Serial.print("Distance: ");
###   Serial.print(distance);
###   Serial.println(" cm");

###   delay(500); // Wait before next measurement
### }

![image](https://github.com/user-attachments/assets/8f78ce87-e0a5-4381-82d8-a177cae33447)

## 🔍 Line-by-Line Explanation
#define TRIG_PIN 9 & #define ECHO_PIN 10
📌 Assign Arduino pins for the sensor.

Serial.begin(9600);
🖥️ Start communication with Serial Monitor.

pinMode(TRIG_PIN, OUTPUT);
⚡ Trig pin will send out sound pulses.

pinMode(ECHO_PIN, INPUT);
🎧 Echo pin will listen for the returned pulse.

digitalWrite(TRIG_PIN, LOW);
🧼 Ensures clean signal start.

delayMicroseconds(2);
⏱️ Small delay to settle the pin.

digitalWrite(TRIG_PIN, HIGH); → delayMicroseconds(10); → LOW
🔊 Sends a 10μs sound pulse from the sensor.

pulseIn(ECHO_PIN, HIGH);
⏱️ Measures how long it takes to get echo.

distance = duration * 0.0343 / 2;
📏 Converts time to distance:

Speed of sound = 343 m/s = 0.0343 cm/µs

Divide by 2 (because the pulse travels to and from the object)

Serial.print()
🖨️ Shows distance in Serial Monitor.

delay(500);
🔁 Half-second delay between readings.

## 📦 Hardware Needed

1 x Arduino UNO

1 x HC-SR04 Ultrasonic Sensor

Jumper wires

Breadboard (optional)

## 🔌 Wiring Guide

![image](https://github.com/user-attachments/assets/0e2b5424-f10e-4ceb-8cd8-1b513692e351)

![WhatsApp Image 2025-05-14 at 3 22 13 AM](https://github.com/user-attachments/assets/0a886c58-4fea-414a-b875-ddf9b63ec762)
