# Blind Movement Helper (Arduino Nano)

A low-cost wearable obstacle-alert prototype designed to help visually impaired users notice nearby obstacles. An HC-SR04 ultrasonic sensor measures the distance ahead. An active buzzer turns ON when a valid reading is **40 cm or less** and turns OFF when the path is clear.

> **Safety note:** This is an educational prototype, not a certified mobility aid. It cannot replace a white cane, guide dog, or other established mobility support. Test carefully with a sighted assistant before any real-world use.

## Features
- Front-facing ultrasonic obstacle detection.
- Audio alert at a threshold of 40 cm.
- Buzzer turns OFF when the obstacle is farther away.
- Invalid/no-echo readings are ignored (buzzer OFF).
- Serial Monitor displays measured distance.
- Compact Arduino Nano-based design.

## Components
- Arduino Nano (ATmega328P)
- HC-SR04 ultrasonic sensor
- Active buzzer module (active-HIGH)
- 9V battery and suitable battery clip
- Jumper wires and mounting frame

## Circuit connections

| Component pin | Arduino Nano pin |
|---|---|
| HC-SR04 VCC | 5V |
| HC-SR04 GND | GND |
| HC-SR04 TRIG | D2 |
| HC-SR04 ECHO | D3 |
| Active buzzer (+) | D4 |
| Active buzzer (-) | GND |
| 9V battery (+) | VIN |
| 9V battery (-) | GND |

See [`images/circuit_diagram.png`](images/circuit_diagram.png).

**Power note:** Never connect a 9V battery to the Nano's 5V pin. For a typical Nano, a regulated 5V supply can go to 5V; an appropriate unregulated input can go to VIN. A rectangular 9V battery may have limited capacity and can give short runtime. Check your exact Nano board's input requirements.

## Flowchart

![Project flowchart](images/flowchart.png)

## Arduino code
The complete sketch is in [`Blind_Movement_Helper.ino`](Blind_Movement_Helper.ino).

### Uploading the code
1. Install and open Arduino IDE.
2. Connect the Nano with a USB data cable.
3. Open `Blind_Movement_Helper.ino`.
4. Select **Tools > Board > Arduino AVR Boards > Arduino Nano**.
5. Select **Tools > Processor > ATmega328P**. If upload fails on a Nano clone, try **ATmega328P (Old Bootloader)**.
6. Select the COM port that appears when the Nano is connected.
7. Click **Verify**, then **Upload**.
8. Open **Tools > Serial Monitor** and set the baud rate to **9600** to view distance readings.

If upload fails with `avrdude: stk500_getsync()`, check the data cable, COM port, processor/bootloader option, USB-serial driver (often CH340 on clones), and ensure nothing is connected to pins D0/RX and D1/TX during upload.

## Testing
1. Power the circuit and keep the sensor facing forward.
2. Open Serial Monitor at 9600 baud.
3. Move a flat object slowly toward the sensor.
4. At a valid distance of 40 cm or less, the active buzzer should turn ON.
5. Beyond 40 cm, or when no echo is received, it should turn OFF.

## Limitations
- One forward-facing sensor cannot detect every obstacle, including some low, narrow, soft, angled, or overhead objects.
- Ultrasonic readings can be affected by surface shape, angle, and environment.
- The buzzer output in this code assumes an **active-HIGH buzzer module**. A passive buzzer or active-LOW module may need different control.
- The device is a prototype and must not be relied on as the user's only navigation aid.

## Team
Developed as a four-member group project. Add your team members' names and contributions here.
