# 🌀 Controlling a CPU Fan with Arduino (5s ON / 5s OFF)

## ✅ What it does:
Turns a CPU fan ON for 5 seconds, then OFF for 5 seconds, and repeats in a loop.

## CODE

### #define FAN_PIN 9

### void setup() {
###   pinMode(FAN_PIN, OUTPUT);  // Set pin as output to control fan
### }

### void loop() {
###   digitalWrite(FAN_PIN, HIGH); // Turn ON fan
###   delay(5000);                 // Wait 5 seconds
###   digitalWrite(FAN_PIN, LOW);  // Turn OFF fan
###   delay(5000);                 // Wait 5 seconds
### }

![image](https://github.com/user-attachments/assets/8867d4f0-2dec-4259-88aa-d21be36c4458)

## 🔍 Line-by-Line Explanation
#define FAN_PIN 9
📍 Assigns pin 9 to the fan control.

pinMode(FAN_PIN, OUTPUT);
⚙️ Sets pin 9 as an OUTPUT to send control signals.

digitalWrite(FAN_PIN, HIGH);
🌀 Turns ON the fan by sending 5V to the control circuit.

delay(5000);
⏱️ Waits 5 seconds while the fan runs.

digitalWrite(FAN_PIN, LOW);
🛑 Turns OFF the fan.

delay(5000);
⏱️ Waits another 5 seconds before repeating.


***

***
# 🌀 Controlling a CPU Fan with Arduino (10s ON / 10s OFF)

## ✅ What it does:
The fan runs for 10 seconds, then stops for 10 seconds, over and over.

## CODE

### #define FAN_PIN 9

### void setup() {
###   pinMode(FAN_PIN, OUTPUT);  // Set fan control pin as output
### }

### void loop() {
###   digitalWrite(FAN_PIN, HIGH); // 🟢 Turn ON the fan
###   delay(10000);                // ⏱️ Wait 10 seconds

###   digitalWrite(FAN_PIN, LOW);  // 🔴 Turn OFF the fan
###   delay(10000);                // ⏱️ Wait 10 seconds
### }


![image](https://github.com/user-attachments/assets/1512acaf-e8b9-4f0e-9780-3fa31fb7ab00)

## 🔍 Line-by-Line Explanation
#define FAN_PIN 9
🔢 Defines pin 9 as FAN_PIN to control the transistor.

pinMode(FAN_PIN, OUTPUT);
⚙️ Sets pin 9 as an output to send ON/OFF signals.

digitalWrite(FAN_PIN, HIGH);
🌀 Activates the transistor → fan turns ON.

delay(10000);
⏱️ Waits for 10 seconds with the fan running.

digitalWrite(FAN_PIN, LOW);
🌫️ Deactivates the transistor → fan turns OFF.

delay(10000);
⏱️ Waits another 10 seconds before starting again.