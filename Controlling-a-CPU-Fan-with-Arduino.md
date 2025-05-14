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

