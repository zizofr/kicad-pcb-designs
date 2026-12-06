# KiCad PCB Designs

Three PCB projects designed in KiCad: a carrier board for an oil tank monitor, a digital voltmeter and a 220 V AC LED lamp. Each folder contains the schematic, the PCB layout and a 3D render.

> **Design process:** all three boards are my own designs, created in KiCad with AI-assisted guidance. I use AI as a tutor while learning circuit design, and I work through each block of every circuit to understand it.

## 1. Oil tank monitor board (`oil-tank-monitor/`)

A two-layer carrier board for an ESP32 DevKit V1 that replaces the breadboard wiring of my [oil tank monitoring system](https://github.com/zizofr), where an ESP32 measures tank level and detects leaks, and a Node-RED dashboard supervises it over MQTT.

- **Controller:** sockets for the ESP32 DevKit V1, with the pins labelled on the board
- **Level sensing:** HC-SR04 ultrasonic sensor, with a resistor divider that brings its 5 V ECHO signal down to 3.3 V
- **Leak detection:** MQ-3 vapor sensor, with a divider on its analog output
- **Outputs:** connector for a dual-relay module driving two pumps, and a buzzer module
- **Power:** sensors and relay module fed from the 5 V rail, with the pumps powered separately
- **Indicators:** status LEDs
- **Layout:** ground pours on both copper layers, no copper under the ESP32 antenna, M3 mounting holes

**Status:** designed in KiCad. ERC and DRC pass with no errors, and the Gerber files are exported for fabrication. The board has not been assembled or tested yet.

![Oil tank monitor schematic](oil-tank-monitor/oil%20tank%20monitor%20schematic.png)
![Oil tank monitor PCB layout](oil-tank-monitor/oil%20tank%20monitor%20pcb.png)
![Oil tank monitor 3D view](oil-tank-monitor/oil%20tank%20monitor%203d.png)

## 2. Digital voltmeter (`voltmeter/`)

A voltmeter board built around an **ATmega328P** with a 16 MHz crystal and a 16x2 LCD.

- **Power:** 7805 regulator with reverse-polarity protection
- **Input stage:** resistor divider with a fuse, clamping diodes and a 5.1 V zener to protect the ADC
- **Programming:** ICSP header
- **Layout:** double-sided PCB with routed traces and a ground pour

**Status:** designed in KiCad.

![Voltmeter schematic](voltmeter/voltmeter%20schematic.png)
![Voltmeter PCB layout](voltmeter/voltmeter%20pcb.png)
![Voltmeter 3D view](voltmeter/voltmeter%203d.png)

## 3. LED lamp (`led-lamp/`)

A compact LED lamp powered from the 220 V AC mains.

- **Rectification:** MB6S bridge rectifier
- **Lighting:** series string of SMD LEDs
- **Passive parts:** current-limiting and bleeder resistors, smoothing capacitors

**Status:** designed in KiCad.

![LED lamp schematic](led-lamp/led%20circuit%20schematic.png)
![LED lamp PCB layout](led-lamp/led%20circuit%20pcb.png)
![LED lamp 3D view](led-lamp/led%20circuit%203d.png)

> ⚠️ **Safety warning:** the LED lamp connects directly to 220 V mains and has no galvanic isolation. Every part of the circuit can be at mains potential. Do not build or touch it unless you know how to work safely with mains voltage. It is shared for educational purposes only.

## Tools

KiCad (schematic capture, ERC and DRC checks, PCB layout, 3D viewer, Gerber export)

## Author

Mohamed Aziz Farhani, IoT Engineering Student at ISITCom Hammam Sousse
[LinkedIn](https://www.linkedin.com/in/mohamed-aziz-farhani-18540a33a)
