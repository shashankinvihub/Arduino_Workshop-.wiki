# 🔊 Blinking a Buzzer Every 0.5 Seconds with Arduino

This simple project makes a buzzer beep on and off every 0.5 seconds using digitalWrite() and delay(). It's similar to blinking an LED, but now we're working with sound!

## CODE

### void setup() {
###   pinMode(8, OUTPUT);  // Set pin 8 as OUTPUT for buzzer
### }

### void loop() {
###   digitalWrite(8, HIGH); // Turn ON buzzer
###   delay(500);            // Wait 0.5 seconds
###   digitalWrite(8, LOW);  // Turn OFF buzzer
###   delay(500);            // Wait another 0.5 seconds
### }

![image](https://github.com/user-attachments/assets/ffd80c68-6b12-428e-899b-d0bb8b6cbd8e)

## 🔍 Line-by-Line Explanation
void setup() {
🛠️ Runs once at the beginning.

Used to set the pin mode for the buzzer.

pinMode(8, OUTPUT);
📌 Sets digital pin 8 as an output pin, which will control the buzzer.

void loop() {
🔁 Repeats continuously.

digitalWrite(8, HIGH);
🔊 Sends 5V to pin 8 → Buzzer turns ON (makes sound).

delay(500);
⏱️ Waits for 0.5 seconds (500 milliseconds) while the buzzer is ON.

digitalWrite(8, LOW);
🔇 Sends 0V to pin 8 → Buzzer turns OFF (silent).

delay(500);
⏱️ Waits another 0.5 seconds before repeating the cycle.

## 🔌 Buzzer Wiring for Arduino UNO

![image](https://github.com/user-attachments/assets/f4ce769b-95f3-44d5-8a3d-596b30606912)

***

***
# 🔊 Beeping a Buzzer Every 2 Seconds with Arduino
This project makes a buzzer turn ON for 2 seconds, then OFF for 2 seconds, repeating forever. It demonstrates how to control timing using the delay() function.

