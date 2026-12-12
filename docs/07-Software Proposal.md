---
title: Software Design
---

# Software Design

## Overview

This page started as our software proposal and has been updated for the final design. Each microcontroller has its own activity diagram, made by the team member who owns it. The Master reads the LiDAR and cliff sensors, decides what to do, and commands the motor driver and spray system.

| Subsystem | Owner | Role |
| --- | --- | --- |
| Master | Owen C. | Starts the system, collects sensor data, and decides on motor and spray actions |
| LiDAR | Landon K. | Reads the LiDAR sensor and reports obstacle values to the Master |
| Cliff | Jaedyn H. | Checks for drop-offs and reports clearance to the Master |
| Motor Driver (MD) | Mimi N. | Compares current and target position and drives the motor |
| Spray | Thanh H. | Turns the sprayer on and off when signaled |

## Software Diagram

![Software activity diagrams for all subsystems](image/SoftwareProposal.png)

**Figure 1:** UML activity diagrams for the Master, LiDAR, Cliff, Motor Driver, and Spray microcontrollers.

Diagram source file: [SoftwareProposal.drawio](image/SoftwareProposal.drawio) (open it with [draw.io](https://app.diagrams.net) using *File → Open from → Device*).

## Subsystem Descriptions

### Master

- **Main:** After it starts, the Master initializes and then runs a continuous **Read → Think → Output** loop.
- **Initialize:** Turns on the HMI and establishes communication with the other boards. If initialization succeeds, it enters a ready state and starts up. If it fails, it enters an error state.
- **Read:** Collects the LiDAR string, the cliff sensor value, and the current motor position (Y).
- **Think:** Turns the LiDAR and cliff readings into true/false conditions. When both conditions are met, it sets the motor output value and actuates the spray.

### LiDAR

- **Main:** Initializes and then loops through **Read → Think → Output**.
- **Read:** Establishes communication with the LiDAR and repeatedly stores incoming LiDAR data.
- **Think:** Evaluates the LiDAR data as true or false and stores the resulting obstacle value.
- **Output:** Sends the obstacle value to the Master.

### Cliff

After start-up, the cliff board sends a signal and runs a clearance check. The result (true or false) is sent as the output, and the board loops back to send the next signal.

### Motor Driver (MD)

The motor driver reads the commanded position, compares the current position (x) with the target (y), and uses encoder output to keep updating that comparison. When the positions differ, it executes the move. It breaks out of the move once the target is reached, then loops back to read the next command.

### Spray

After start-up and initialization, the spray board waits for a signal from the Master. When the signal is true, it turns the sprayer on and keeps checking whether the signal is still active. When the signal goes false, it turns the sprayer off and returns to waiting for the next signal.

## Final Design: How the Integrated Software Works

During integration, the Master, LiDAR and Motor Driver software was written to work together, and the link between the Master and the LiDAR board was tested on the real boards in both directions. The structure in Figure 1 stayed the same (each board initializes, then loops through Read → Think → Output), but the messages between the boards became more detailed and safer. The message formats are described on the [Team Block Diagram](06-team-block-diagram.md#message-structure) page.

### Master (as built)

- **Read:** UART2 receives the LiDAR board's message on RD1/RD2 at 9600 baud. An interrupt parses each line into the obstacle flag, the closest distance and the detection range, and records when it arrived.
- **Think:** The LiDAR is treated as one of three states: CLEAR, OBSTACLE, or LOST (no message for 1 second, PR-14). The motors may only run while the operator has started printing **and** the LiDAR state is CLEAR.
- **Output:** While driving is allowed, RD3 toggles every 5 ms (100 Hz) as the drive signal to the Motor Driver. The LCD shows the LiDAR state, closest distance, detection range, message count and message age. LED1 flashes for every LiDAR message, LED2 is on while the robot must stop, and LED3 is on while the motors are driving.
- **Operator controls:** UP and DOWN on the System Status screen send `+` and `-` to change the LiDAR detection range, and SELECT runs an LED test on the Master's LEDs and then on the LiDAR board's LEDs (`T`). On the Start Printing screen, UP runs a 5-second full-speed motor test that ignores the LiDAR.

### LiDAR (as built)

- **Read:** UART1 receives the 360° ToF LiDAR at 230400 baud, and every 47-byte packet is checked with a CRC-8.
- **Think:** At the end of each scan (about 10 per second), the board counts the points inside a ±30° cone in front of the robot that are closer than the detection range (500 mm by default). Three or more points mean OBSTACLE. It only returns to CLEAR after several clear scans, so the output does not flicker.
- **Output:** Sends `F,DDDD,RRRR` to the Master every 100 ms and immediately when the flag changes. If the LiDAR stops sending data for 300 ms, the board reports OBSTACLE, so the robot never drives blind.

### Motor Driver (as built)

- **Read:** The board watches the Master's drive signal on RC7.
- **Think:** The motors may run only while the signal keeps toggling. If the line stays still for 150 ms (Master stopped it, cable unplugged, or Master reset), the answer is STOP.
- **Output:** Both motors forward, or all motor outputs off. Forward and reverse of one motor are never on together, with a 10 ms dead time between changes.

### Cliff (as built)

- **Read:** Two Vishay TCRT5000 reflective IR sensors, on the left and right sides of the robot, are read on ADC pins RA0 and RA1. Their IR LEDs are powered directly from the board's supply.
- **Think:** Each reading is compared with a calibrated threshold to detect loss of ground (a drop-off).
- **Output:** A single digital signal on RD2 goes to the Master, which reads it on RF0: high means a cliff, low means the sensor sees floor. The Master's input has a pull-up, so an unplugged or unpowered Cliff board also reads as a cliff and the robot stops. Yellow and red LEDs show which side detected the drop-off. In our final test the signal followed the right sensor only, because the left sensor's reading was not responding yet.

### Spray (as built)

- **Read:** Spray commands arrive from the Master over UART at 9600 baud on Connector 2 (RX on RC3, TX on RC2). The Master sends single characters: `1` turns the spray on, `0` turns it off, and `?` asks for the status. While spraying, the Master repeats `1` every 200 ms, and the Spray board turns itself off if the `1`s stop arriving, so a pulled cable or a reset Master cannot leave it spraying (PR-12).
- **Output:** RB3 drives the gate of an IRLZ44N logic-level MOSFET that switches the 12 V solenoid valve, with a 1N5819 flyback diode across the solenoid. A 100 kΩ gate pull-down keeps the valve closed at reset, and a red "SPRAY ON" LED lights while the solenoid is on.

In our final integration test, the Master firmware reads the LiDAR board, sends the drive signal to the Motor Driver, sends spray commands to the Spray board, and reads the Cliff board's signal. It only drives and sprays while the LiDAR reports a clear path and the Cliff board sees floor. The Master's Start Printing screen has a 5-second motor test (UP) and spray test (DOWN), and its System Status screen shows the live cliff signal. A photo of the bench test is on the [Resources](resources.md) page.

## Software Version 2.0

Integration showed what we would change in a second version of the software.

1. **One message format for every board.** The LiDAR link uses short ASCII lines, and the Motor Driver uses a toggling pin. In Version 2.0, every board would use the same framed message: a start character, a board ID, a message type, the data and a checksum. The Master could then parse every board with one routine, detect corrupted messages instead of trusting them, and new boards could be added without inventing a new format. It would also make the logs easier to read during debugging.
2. **Real motor commands with encoder feedback.** The drive signal only means "drive forward" or "stop". That was the fastest safe way to get the robot moving, but it can't steer or place marks accurately (PR-1). Version 2.0 would send speed and direction for each motor, or a target position, as in our original proposal (Figure 1), and the Motor Driver would close the loop with its encoders and report its position back to the Master. The drive signal's safety rule would be kept: if the commands stop arriving, the motors stop.
3. **A non-blocking Master loop.** The Master's menu code waits inside loops while a button is held, and the LED test uses fixed delays. To keep this from stopping the robot by accident, the time-critical parts (the drive signal and the LiDAR timeout) were moved into the 1 ms timer interrupt. In Version 2.0, the whole Master would be written as a state machine that never waits, so the LCD, the buttons, the sensors and the motor commands all keep running at the same time, and adding more boards cannot slow down the safety checks.
4. **A start-up handshake with every board, including Cliff and Spray (PR-13).** The Master currently has no start-up check: it learns that the LiDAR board is present only when its messages arrive, and it cannot tell an unplugged Cliff board from a real cliff. In Version 2.0, the Master would ask each board for its ID and firmware version at power-up, show any board that does not answer on the LCD, and refuse to drive until every board has answered. This matches the "safe start-up" step in our proposal and would make a missing or wrong board obvious right away.
5. **Use more of the LiDAR data.** The LiDAR board already measures the full 360° scan, but it only sends one flag and one distance. Version 2.0 would also send the direction of the closest obstacle, so the Master could slow down as obstacles get closer and steer around them instead of only stopping.
6. **Settings from the Master.** The LiDAR range can already be changed from the Master's buttons. In Version 2.0, every board's settings (for example, the LiDAR cone angle and the motor speed) would be readable and changeable from the Master's LCD and saved in each board's EEPROM, so the robot could be tuned in the field without a laptop.

## Why We Structured the Software This Way

- **One diagram per microcontroller.** Our [block diagram](06-team-block-diagram.md) has five boards, so the software has five diagrams. Each team member designed the software for the board they own, which lets everyone develop and test their firmware separately before integration.
- **The same Read → Think → Output loop on every board.** Using one common structure makes every board's code predictable and easy to review. It also means the same debugging approach works on every board.
- **Every board loops forever.** No diagram ends in a dead end. After each pass, each board returns to the start of its loop, so the robot keeps working without a power cycle, and a board can recover from a bad reading on its next pass.
- **Decisions are made in one place.** Subsystem boards only report data (LiDAR, Cliff) or carry out commands (Motor Driver, Spray). Only the Master combines the sensor results and decides what to do. This keeps the safety logic in one place instead of spread across five boards.
- **Safety checks before action.** The Master only drives and sprays when both the LiDAR and Cliff checks are clear. If either check fails, the robot does not move or mark.
- **Safe start-up.** The Master confirms communication with the other boards during initialization. If that fails, it goes to an error state instead of driving with missing information.

## How the Software Meets Our Product Needs

| Product need (from [User Needs](04-%20User%20Needs%20and%20Benchmarking.md)) | How the software handles it |
| --- | --- |
| Detect and avoid obstacles (needs #1, #60) | The LiDAR board checks for obstacles on every loop, and the Master stops motion when one is detected. |
| Detect cliff edges to prevent fall-offs (need #65) | The Cliff board runs a clearance check on every loop, and the Master only drives when it is clear. |
| Place marks accurately (need #21) | The Motor Driver compares current and target position using encoder feedback until the target is reached. |
| Prevent spills and stray marks (need #29) | The Spray board only sprays while the Master's signal is active, and turns off as soon as it ends. |
| Clear diagnostic feedback when a fault occurs (need #58) | The Master enters an error state if communication fails during start-up. |
| Recover from communication problems (need #55) | Every board loops continuously, so a missed reading is replaced on the next pass. |
