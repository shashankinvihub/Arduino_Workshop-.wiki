# 👁️‍🗨️ IR Obstacle Sensor with Arduino

## ✅ What it does:

The IR sensor detects nearby objects (like a hand or wall).

When an object is detected, the sensor outputs LOW.

We can use this to turn ON an LED or print a message to the Serial Monitor.

## CODE

### #define IR_PIN 2     // IR sensor output connected to pin 2
### #define LED_PIN 13   // LED pin (built-in or external)

### void setup() {
###   pinMode(IR_PIN, INPUT);       // IR sensor as input
###   pinMode(LED_PIN, OUTPUT);     // LED as output
###   Serial.begin(9600);           // Start serial monitor
### }

### void loop() {
###   int irValue = digitalRead(IR_PIN); // Read IR sensor

###   if (irValue == LOW) { // Object detected
###     digitalWrite(LED_PIN, HIGH);     // Turn ON LED
###     Serial.println("Object Detected! 👀");
###   } else {
###     digitalWrite(LED_PIN, LOW);      // Turn OFF LED
###     Serial.println("No Object");
###   }

###   delay(500); // Wait before next reading
### }

![image](https://github.com/user-attachments/assets/77f3da94-affe-47ad-8689-2bccd1bee1f7)


## 🔍 Line-by-Line Explanation
#define IR_PIN 2
🎯 Assigns digital pin 2 for the IR sensor signal.

#define LED_PIN 13
💡 LED will show object detection (optional visual cue).

pinMode(IR_PIN, INPUT);
🔌 Sets IR sensor as input to read HIGH/LOW signal.

pinMode(LED_PIN, OUTPUT);
💡 Sets LED pin as output.

digitalRead(IR_PIN)
🧠 Reads the sensor:

LOW = Object detected

HIGH = No object

digitalWrite(LED_PIN, HIGH);
💡 Turns on LED when object is near.

Serial.println("Object Detected!");
🖨️ Prints message to Serial Monitor.

## 📦 Hardware Needed

![image](https://github.com/user-attachments/assets/8155edb1-e72a-4072-82ac-55df2fe21a99)

## 🔌 Wiring Guide

![image](https://github.com/user-attachments/assets/a3516cb7-f4f0-48a8-bfa6-d52e1484f515)

## 📊 What You’ll See in Serial Monitor (OUTPUT)

### No Object
### Object Detected! 👀
### Object Detected! 👀
### No Object
### ...

