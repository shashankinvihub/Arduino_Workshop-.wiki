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

## CODE

### void setup() {
###   pinMode(8, OUTPUT);  // Set pin 8 as OUTPUT for buzzer
### }

### void loop() {
###   digitalWrite(8, HIGH); // Turn ON buzzer
###   delay(2000);           // Wait 2 seconds (2000 milliseconds)
###   digitalWrite(8, LOW);  // Turn OFF buzzer
###   delay(2000);           // Wait another 2 seconds
### }

![image](https://github.com/user-attachments/assets/9dabdd2d-f7c9-476b-8055-7aa7f08cbeed)

## 🔍 Line-by-Line Explanation
void setup() {
🛠️ Called once when the Arduino starts.

Used for initial setup of pin behavior.

pinMode(8, OUTPUT);
📌 Configures pin 8 as an output pin.

Needed to send signals to the buzzer.

void loop() {
🔁 Repeats endlessly after setup.

digitalWrite(8, HIGH);
🔊 Sends 5V to pin 8 → buzzer turns ON (starts beeping).

delay(2000);
⏱️ Waits for 2 seconds while the buzzer is ON.

digitalWrite(8, LOW);
🔇 Sends 0V to pin 8 → buzzer turns OFF (silent).

delay(2000);
⏱️ Waits another 2 seconds before turning the buzzer back ON.

## 🔌 Buzzer Wiring for Arduino UNO

![image](https://github.com/user-attachments/assets/019bc26e-8975-4d05-aaf1-123225ac420a)


***

***

# 🎼 Buzzer Playing Increasing Frequencies (Tones) with Arduino

This version plays five increasing tones, each for 0.5 seconds, with a short delay between them.

## CODE

### #define BUZZER_PIN 8

### void setup() {
###   pinMode(BUZZER_PIN, OUTPUT); // Set buzzer pin as OUTPUT
### }

### void loop() {
###   tone(BUZZER_PIN, 200); // Play 200 Hz
###   delay(500);

###   tone(BUZZER_PIN, 400); // Play 400 Hz
###   delay(500);

###   tone(BUZZER_PIN, 600); // Play 600 Hz
###   delay(500);

###   tone(BUZZER_PIN, 800); // Play 800 Hz
###   delay(500);

###   tone(BUZZER_PIN, 1000); // Play 1000 Hz
###   delay(500);

###   noTone(BUZZER_PIN); // Stop buzzer
###   delay(2000);        // Pause before repeating
### }




![image](https://github.com/user-attachments/assets/dae4da0a-0e0b-48c2-8afa-29b9b50ba6df)

## 🔍 Line-by-Line Explanation
#define BUZZER_PIN 8
🏷️ Defines pin 8 as BUZZER_PIN for cleaner code.

pinMode(BUZZER_PIN, OUTPUT);
⚙️ Sets the buzzer pin as output.

tone(BUZZER_PIN, 200);
🔊 Starts playing a 200 Hz tone on pin 8.

delay(500);
⏱️ Waits 0.5 seconds while tone plays.

... Repeats for 400 Hz, 600 Hz, 800 Hz, and 1000 Hz.

noTone(BUZZER_PIN);
❌ Stops the buzzer.

delay(2000);
⏸️ Adds a pause before the sequence restarts.

## 🔌 Buzzer Wiring (for Arduino UNO)

![image](https://github.com/user-attachments/assets/fdd5dbaf-a084-4f4b-861c-9eb4890747e2)

