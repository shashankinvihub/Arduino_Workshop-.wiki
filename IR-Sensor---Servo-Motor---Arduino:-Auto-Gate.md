# 🚪 IR Sensor + Servo Motor + Arduino: Auto Gate

## ✅ What it does:

When the IR sensor detects an object (like a hand or person),
➜ the servo motor rotates to open the gate.

After a short delay,
➜ the servo rotates back to close the gate.

## CODE
### #include <Servo.h>

### #define IR_PIN 2          // IR sensor output pin
### #define SERVO_PIN 9       // Servo motor signal pin

### Servo gateServo;

### void setup() {
###   pinMode(IR_PIN, INPUT);       // IR sensor as input
###   gateServo.attach(SERVO_PIN);  // Attach servo to pin 9
###   gateServo.write(0);           // Start with gate closed
###   Serial.begin(9600);
### }

### void loop() {
###   int irValue = digitalRead(IR_PIN); // Read IR sensor

###   if (irValue == LOW) { // Object detected
###     Serial.println("Object Detected! Opening Gate...");
###     gateServo.write(90); // Rotate servo to open gate
###     delay(3000);         // Wait for 3 seconds
###     Serial.println("Closing Gate...");
###     gateServo.write(0);  // Rotate back to close gate
###     delay(1000);         // Small delay before next reading
###   } else {
###     Serial.println("No Object Detected.");
###   }

###   delay(300); // Check every 300ms
### }

![image](https://github.com/user-attachments/assets/9b879c5a-1c7d-470d-a818-e6b4d3cff438)

## 🔍 Line-by-Line Explanation
#include <Servo.h>
📦 Includes the servo motor control library.

#define IR_PIN 2
👁️ IR sensor signal connected to digital pin 2.

#define SERVO_PIN 9
🔁 Servo motor connected to pin 9.

gateServo.attach(SERVO_PIN);
🔗 Initializes and attaches the servo to pin 9.

gateServo.write(0);
🚪 Set servo to 0° (closed position) at start.

digitalRead(IR_PIN)
🧠 Reads whether object is detected.

gateServo.write(90);
📬 Opens the gate (rotate to 90°).

gateServo.write(0);
📪 Closes the gate (back to 0°).

![image](https://github.com/user-attachments/assets/88f69e93-b423-4533-ba44-bfdce54cc4bb)

![image](https://github.com/user-attachments/assets/b374a7ed-63e9-42c4-8283-139465374803)

