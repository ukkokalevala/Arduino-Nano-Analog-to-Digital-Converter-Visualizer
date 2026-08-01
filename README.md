How It Works

A potentiometer is connected to the Arduino Nano. As the knob is turned, the voltage on the center pin changes between 0V and 5V.

The Arduino measures this voltage using its 10-bit ADC. A 10-bit ADC can represent 1,024 different levels, producing values from:

* 0 = 0 volts
* 1023 = 5 volts

The Arduino then converts this 10-bit value into an 8-bit value ranging from:

* 0 = minimum
* 255 = maximum

The Arduino sends both values to the computer through the USB serial connection.

Processing Display

The Processing program receives the data and displays it in several ways:

Voltage

Shows the actual input voltage applied to the analog pin.

10-Bit ADC Value

Displays the raw Arduino reading from 0 to 1023.

8-Bit Value

Shows the converted value from 0 to 255, which is commonly used in digital systems and computer graphics.

Binary Display

Shows the 8-bit value as a binary number made up of ones and zeros.

Example:

* Decimal: 128
* Binary: 10000000

### Binary LEDs

Eight on-screen LEDs represent the eight bits of the binary number.

Example:

* 11111111 = all LEDs ON
* 00000000 = all LEDs OFF
* 10101010 = alternating LEDs ON and OFF

### Live Graph

The graph continuously plots the ADC value over time, allowing users to see how the signal changes as the potentiometer is turned.

## What Students Learn

This project demonstrates:

* Analog and digital signals
* Voltage measurement
* Analog-to-Digital Conversion (ADC)
* 10-bit resolution (0–1023)
* 8-bit resolution (0–255)
* Binary numbers
* Serial communication
* Real-time data visualization

## Key Concept

The Arduino does not understand voltage directly. It converts the analog voltage into a digital number that a computer can process.

Signal Flow:

Potentiometer → Voltage → Arduino ADC → Digital Number → Serial Data → Processing Visualization

This is the same basic principle used in sensors, digital instruments, industrial control systems, robotics, and modern computer hardware.
