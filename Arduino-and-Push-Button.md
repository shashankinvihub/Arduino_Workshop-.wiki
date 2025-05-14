# 🔘 Arduino + Push Button (Pull-Up) + LED Project
This circuit uses the Arduino’s internal pull-up resistor so you don’t need an external one. When you press the button, the LED turns ON. When you release it, the LED turns OFF.

## 🧠 How It Works

With INPUT_PULLUP, the button pin reads HIGH by default.

When you press the button, it connects to GND → the pin reads LOW → LED turns ON.

When you release the button, pin reads HIGH → LED turns OFF.

## CODE

### #define BUTTON_PIN 2  // Push button connected to pin 2
### #define LED_PIN 13     // Built-in LED or external LED on pin 13

### void setup() {
###   pinMode(BUTTON_PIN, INPUT_PULLUP); // Use internal pull-up resistor
###   pinMode(LED_PIN, OUTPUT);          // Set LED pin as output
### }

### void loop() {
###   int buttonState = digitalRead(BUTTON_PIN); // Read the button

###   if (buttonState == LOW) {
###     digitalWrite(LED_PIN, HIGH); // Button pressed ➜ Turn ON LED
###   } else {
###     digitalWrite(LED_PIN, LOW);  // Button released ➜ Turn OFF LED
###   }
### }

![image](https://github.com/user-attachments/assets/6cde1dd1-701e-450f-8e77-4cee7a8aff85)

## 🔍 Line-by-Line Explanation

#define BUTTON_PIN 2
📍 Assigns pin 2 for the push button.

#define LED_PIN 13
💡 Assigns pin 13 for the LED (built-in or external).

pinMode(BUTTON_PIN, INPUT_PULLUP);
🧲 Enables the internal pull-up resistor for the button pin.

pinMode(LED_PIN, OUTPUT);
⚡ Configures the LED pin as an output.

digitalRead(BUTTON_PIN)
🧠 Reads button state:

LOW means button is pressed

HIGH means button is not pressed

digitalWrite(LED_PIN, HIGH);
💡 Turns the LED ON.

digitalWrite(LED_PIN, LOW);
💡 Turns the LED OFF.

## 🔌 Circuit Diagram Explanation (Pull-Up Logic)

## 🧰 Components Needed:

1 x Arduino UNO

1 x Push Button 🔘

1 x LED 💡

1 x 220Ω resistor (for LED)

Jumper wires

Breadboard

## ⚙️ Connections:

![image](https://github.com/user-attachments/assets/37b613e1-4558-4739-878f-a63c8b7fd1e4)


***


***

# 🔘 Arduino + Push Button (Pull-Down) + LED Project

## ✅ What it does:

When the button is pressed, the LED turns ON.

When released, the LED turns OFF.

## 🧠 How It Works

With pull-down resistor, the button pin is normally connected to GND → reads LOW.

When the button is pressed, the pin is connected to 5V → reads HIGH → LED turns ON.

## CODE

### #define BUTTON_PIN 2
### #define LED_PIN 13

### void setup() {
###   pinMode(BUTTON_PIN, INPUT);  // No internal pull-up
###   pinMode(LED_PIN, OUTPUT);    // LED output
### }

### void loop() {
###   int buttonState = digitalRead(BUTTON_PIN); // Read button

###   if (buttonState == HIGH) {
###     digitalWrite(LED_PIN, HIGH); // Turn ON LED
###   } else {
###     digitalWrite(LED_PIN, LOW);  // Turn OFF LED
###   }
### }

![image](https://github.com/user-attachments/assets/8820d536-1558-4f35-b452-f63a3389af88)

## 🔍 Line-by-Line Explanation

#define BUTTON_PIN 2
🔢 Sets pin 2 for the button.

#define LED_PIN 13
💡 Sets pin 13 for the LED.

pinMode(BUTTON_PIN, INPUT);
🔌 Sets button pin as input — no pull-up, we’ll use a physical pull-down resistor.

pinMode(LED_PIN, OUTPUT);
💡 Sets the LED pin as output.

digitalRead(BUTTON_PIN)
🧠 Reads HIGH if pressed, LOW if not.

## 🔌 Wiring Diagram – Pull-Down Logic

## 🧰 Components Needed:
1 x Arduino UNO

1 x Push Button 🔘

1 x LED 💡

1 x 220Ω resistor (for LED)

1 x 10kΩ resistor (for pull-down)

Breadboard + jumper wires

## ⚙️ Connections

![image](https://github.com/user-attachments/assets/0183c3ac-71b1-4c38-8846-0d1aae5838d4)

