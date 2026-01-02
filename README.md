🚀 My Arduino Projects on Wokwi
Welcome to my collection of Arduino and electronics projects! 
This repository serves as a hub for all my simulations created on Wokwi. 
You can run these projects directly in your browser without needing any physical hardware.

🐍 Snake Game on OLED
https://wokwi.com/projects/434182793586211841
A fully functional retro Snake game built with an Arduino Uno. This project features real-time movement and sound effects.
Hardware used: Arduino Uno, SSD1306 OLED Display (128x64), Analog Joystick, Buzzer, and DS3231 RTC module.
Key Features: * Smooth snake movement controlled by an analog joystick.
Dynamic collision detection (walls and self).
Sound feedback via buzzer.
High-contrast graphics using the Adafruit_GFX library.

📏 Ultrasonic Distance Meter
https://wokwi.com/projects/436273433337159681
A precise distance measurement system using an ultrasonic sensor and an I2C LCD display. 
This project is ideal for learning how to handle real-world sensor data and visual output.
Hardware used: Arduino Uno, HC-SR04 Ultrasonic Sensor, 16x2 LCD Display (with I2C adapter), and a Buzzer.
Key Features:
Real-time distance calculation using the trig and echo pins on digital pins 11 and 12.
Clear data visualization on a 16-column, 2-line LCD display.
Integrated buzzer on digital pin 2, allowing for proximity alerts or sound feedback.
Efficient I2C communication (address 0x27) to minimize wiring.

📡 Arduino Radar System
https://wokwi.com/projects/451968212677120001
A smart scanning system that uses a servo motor to rotate an ultrasonic sensor, creating a 180-degree radar sweep. 
This project simulates how real-world radar maps its surroundings.
Hardware used: Arduino Uno, HC-SR04 Ultrasonic Sensor, SG90 Servo Motor, and a Buzzer.
Key Features:
Automated 180-degree sweep using a for loop to control the servo position.
Real-time distance detection at every angle of the sweep.
Integrated buzzer on digital pin 7 for audible object detection alerts.
Precise timing using delay(15) for smooth servo movement and accurate sensor readings.

🌡️ Temperature Monitor with RGB Alerts
https://wokwi.com/projects/432271141643188225
An advanced environmental monitoring system that measures temperature and provides both visual (LED/LCD) and audible feedback based on thermal thresholds.
Hardware used: Arduino Uno, NTC Temperature Sensor, 16x2 LCD (I2C), RGB LED (or multiple LEDs), and a Buzzer.
Key Features:
Dynamic Visuals: Displays live Celsius readings on an LCD screen.
Smart Indicators: Changes LED colors based on temperature ranges (Cold, Normal, Hot).
Precision Math: Uses the Steinhart-Hart equation (Beta coefficient) to convert analog signals into accurate temperature data.
Alert System: Configurable thresholds (hoTemp = 26, coldTemp = 15) to trigger specific output pins.

🔐 Security Gate System
https://wokwi.com/projects/436117707963061249
A password-protected entry system using a 4x4 matrix keypad and an I2C LCD. 
Perfect for learning about user input validation and security logic.
Hardware: Arduino Uno, 4x4 Keypad, LCD 16x2 (I2C).
Key Features: Password entry ("1234"), real-time feedback on the display, and row/column mapping for the keypad matrix.


