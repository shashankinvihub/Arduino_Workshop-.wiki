# 💡 Turning ON an LED with Arduino

Controlling an LED is one of the first and most important steps in learning how to use an Arduino. This simple project will help you understand how to use digital output pins to control real hardware.

## CODE

### void setup() {
###   pinMode(13, OUTPUT);  // Set digital pin 13 as output
### }

### void loop() {
###   digitalWrite(13, HIGH);  // Turn the LED on
### }

![image](https://github.com/user-attachments/assets/60b46e7e-c93d-4468-93a4-758b368afc84)

## 🔍 Line-by-Line Code Explanation

void setup() {
🛠️ This function runs once when the Arduino starts.

Used to initialize settings.

pinMode(13, OUTPUT);
📌 Configures digital pin 13 as an output pin.

This tells Arduino that pin 13 will be used to send power (not read input).

void loop() {
🔁 This function repeats forever while the Arduino is running.

digitalWrite(13, HIGH);
⚡ Sends HIGH voltage (5V) to pin 13, which turns ON the LED.

## 🔌 Pin Explanation of Arduino UNO

![image](https://github.com/user-attachments/assets/4fbca6e0-f501-4b23-a4a2-591acb9975dd)


***

***
# 💡 Blinking an LED Every 5 Seconds with Arduino

In this project, you'll learn how to make an LED turn ON and OFF with a 5-second delay between each action. It's a simple and clear way to understand timing in Arduino using the delay() function.

## CODE

### void setup() {
###   pinMode(13, OUTPUT);  // Set pin 13 as OUTPUT
### }

### void loop() {
###   digitalWrite(13, HIGH); // Turn ON LED
###   delay(5000);            // Wait 5 seconds (5000 milliseconds)
###   digitalWrite(13, LOW);  // Turn OFF LED
###   delay(5000);            // Wait another 5 seconds
### }

![image](https://github.com/user-attachments/assets/46f45d13-f947-47da-9fc5-bd8a6092721d)

## 🔍 Line-by-Line Explanation
void setup() {
🛠️ Called once at startup.

Used for initial configuration.

pinMode(13, OUTPUT);
📌 Tells Arduino that pin 13 will be used as an output pin (to control the LED).

void loop() {
🔁 Runs continuously after setup().

digitalWrite(13, HIGH);
⚡ Sends 5V to pin 13.

Turns the LED ON. 💡

delay(5000);
⏱️ Waits for 5000 milliseconds = 5 seconds.

digitalWrite(13, LOW);
❌ Turns pin 13 LOW (0V).

Turns the LED OFF. 🌑

delay(5000);
⏱️ Waits another 5 seconds before the loop repeats.

## 🔌 Pin Connection for Arduino UNO

![image](https://github.com/user-attachments/assets/e70f89a8-1e01-4b01-848a-893c8bb97791)

***

***
# 💡 Blinking an LED Every 0.5 Seconds with Arduino
In this version, the LED will blink quickly, turning ON and OFF every 0.5 seconds (500 milliseconds) using the delay() function.

## CODE

### void setup() {
###   pinMode(13, OUTPUT);  // Set pin 13 as OUTPUT
### }

### void loop() {
###   digitalWrite(13, HIGH); // Turn ON LED
###   delay(500);             // Wait 0.5 seconds (500 milliseconds)
###   digitalWrite(13, LOW);  // Turn OFF LED
###   delay(500);             // Wait another 0.5 seconds
### }

![image](https://github.com/user-attachments/assets/0d844597-26c8-491f-844e-4c0ceb1489c0)

## 🔍 Line-by-Line Explanation

void setup() {
🛠️ Runs once when Arduino powers on.

Used for setup and configuration.

pinMode(13, OUTPUT);
📌 Tells Arduino to use pin 13 as an output pin, so it can power the LED.

void loop() {
🔁 Runs repeatedly forever.

digitalWrite(13, HIGH);
⚡ Turns ON the LED by applying 5V to pin 13. 💡

delay(500);
⏱️ Pauses for 0.5 seconds (500 milliseconds).

digitalWrite(13, LOW);
❌ Turns OFF the LED (0V to pin 13). 🌑

delay(500);
⏱️ Waits another 0.5 seconds before the next blink.

## 🔌 Pin Connections (for Arduino UNO)

![image](https://github.com/user-attachments/assets/e164514c-ba8e-4d8b-b461-aeadb9e3d583)


***

***
