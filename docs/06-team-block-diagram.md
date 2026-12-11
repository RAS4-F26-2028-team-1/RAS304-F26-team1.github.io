---
title: Team Block Diagram
---

# Team Block Diagram

![OpenField team block diagram](image/BlockDiagram.png)

**Figure 1:** Team block diagram for Project OpenField, showing the Master board and the four subsystem boards.

## How the System Is Connected

One **Master** board connects to four subsystem boards, one per team member:

| Subsystem | Owner | Key Components | Connection to Master |
| --- | --- | --- | --- |
| Master | Owen C. | PIC18F57Q43 Curiosity Nano, LCD (UART), dial input | Hub: four 8-pin ribbon connectors |
| LiDAR | Landon K. | PIC18F57Q43 Curiosity Nano, ToF LiDAR on a daughter board (UART) | UART over Connector 1 |
| Spray | Thanh H. | PIC18F57Q43 Curiosity Nano, 12 V solenoid valve switched by an IRLZ44N logic-level MOSFET (RB3) | UART over Connector 2 (Spray TX on RC2 → ribbon pin 5, ribbon pin 7 → Spray RX on RC3) |
| Motor Driver | Mimi N. | PIC18F57Q43 Curiosity Nano, left and right motor drivers, two DC motors | Drive signal (Master RD3 → Motor Driver RC7) over Connector 3 |
| Cliff | Jaedyn H. | PIC18F57Q43 Curiosity Nano, two Vishay TCRT5000 reflective IR sensors (left and right, read on ADC pins RA0/RA1) | UART over Connector 4 (Cliff TX on RD1 → ribbon pin 2, ribbon pin 1 → Cliff RX on RD2) |

Every board connects to the Master through its own **8-contact ribbon cable**. The boards were planned to use a **UART** link (TX/RX) each. In the final design, the Motor Driver instead receives a simple drive signal from the Master (see [Message Structure](#message-structure) below). Subsystem boards never talk to each other directly. All communication goes through the Master.

## Message Structure

We chose the format of each link based on what the two boards need to tell each other, and on what is safe if the link fails.

### LiDAR → Master (UART, 9600 baud, 8N1)

The LiDAR board sends one line of text every 100 ms, and immediately when the obstacle flag changes:

```
F,DDDD,RRRR
```

| Field | Meaning | Example |
| --- | --- | --- |
| `F` | `1` = obstacle in front of the robot, `0` = clear | `1` |
| `DDDD` | Closest point in the detection cone, in mm (4 digits, `9999` = nothing there) | `0466` |
| `RRRR` | Detection range currently in use, in mm | `0500` |

Example: `1,0466,0500` means "obstacle, the closest object is 466 mm away, the detection range is 500 mm."

### Master → LiDAR (UART, same link)

| Command | Meaning |
| --- | --- |
| `T` | Run the LED test on the LiDAR board (red, green, then both) |
| `+` / `-` | Switch to the next longer / shorter detection range (300, 500, 800 or 1200 mm) |

### Master → Motor Driver (drive signal)

While the robot should drive, the Master toggles RD3 every 5 ms (a 100 Hz square wave). The Motor Driver runs both motors forward only while the toggling keeps arriving. A line that stays high or low for 150 ms means STOP.

### Why we chose these formats

- **Readable text for the LiDAR link.** Short ASCII lines can be read directly in a serial terminal and on the Master's LCD, which made integration and debugging much faster than a binary format. Fixed-width fields (always 4 digits) keep the Master's parser simple, and a newline ends every message so the Master can't lose its place.
- **The flag comes first.** The obstacle flag is the most important value, so it is the first character. The distance and range were added later and the Master accepts `F`, `F,DDDD` or `F,DDDD,RRRR`, so older and newer firmware still work together.
- **Repeated messages instead of one-time events.** Because the LiDAR board repeats its message every 100 ms, the Master can treat 1 second of silence as "LiDAR board lost" (PR-14) and stop the robot.
- **"No signal" means stop.** The Motor Driver only drives while the signal is actively toggling. A broken wire, an unplugged cable, a crashed or reset Master, or a Master that wants to stop all look the same to the Motor Driver: a still line, so the motors stop. A plain high/low level could not tell "drive" apart from "wire stuck high".
- **Works across different logic voltages.** The Master's outputs on these links are open-drain and the receiving boards use pull-ups and TTL input levels, so boards running at 3.3 V and 5 V can connect directly.

## Top 5 Changes to the Software Design

These are the biggest changes since our [software proposal](07-Software%20Proposal.md). Figure 1 on that page shows the original activity diagrams, and the "Final Design" section there describes how each board works now.

1. **The LiDAR output became a full message instead of a true/false value.** In the proposal, the LiDAR board's Think step produced a single true/false obstacle value for the Master. During integration we found that a bare flag didn't tell the operator anything useful when the robot stopped, or show whether the LiDAR was set up correctly. We changed the output to `F,DDDD,RRRR`, which adds the distance to the closest object and the detection range in use. The Master now shows both on its LCD, while the flag still comes first so the stop decision is unchanged.
2. **The LiDAR link became two-way.** The proposal only had data flowing from the LiDAR board to the Master. That meant changing the detection range or checking the LiDAR board's LEDs required a laptop plugged into the LiDAR board. We added three one-character commands from the Master (`T`, `+` and `-`). Now the operator can change the range and run an LED test of both boards from the Master's buttons, without a laptop.
3. **The Motor Driver now follows a drive signal instead of position commands.** The proposal's Motor Driver diagram read a target position and compared it with encoder feedback. For the integrated build, we replaced this with a simpler 100 Hz drive signal on RD3: the motors run only while the signal keeps toggling. This got the robot driving with a built-in fail-safe, and real position commands are planned for [Software Version 2.0](07-Software%20Proposal.md#software-version-20).
4. **Lost boards are detected all the time, not only at start-up.** The proposal checked communication once, during the Master's Initialize step. A cable could still come loose after start-up, and the robot would keep acting on old data. We added timeouts that run continuously: the LiDAR board reports OBSTACLE if its sensor goes quiet for 300 ms, the Master treats 1 second without a LiDAR message as "LiDAR board lost" and stops, and the Motor Driver stops if the drive signal goes still for 150 ms.
5. **Time-critical work moved into a timer interrupt, and diagnostics were added.** In the proposal, Read, Think and Output all ran in the Master's main loop. But the Master's menu code waits while buttons are held and during the LED test, which could delay the drive signal or the timeout checks. We moved the LiDAR receiver, the 1 ms clock, the timeouts and the drive signal into interrupts, so they keep running no matter what the menus are doing. The first time we connected the boards, the Master saw no data, and we found the cause by adding a diagnostic line to the LCD. It shows the level of each receive pin and a count of raw bytes, and it showed the LiDAR data was on different pins than expected. The Master now checks both pins automatically.

## Why We Structured It This Way

- **One board per team member.** Each person owns a complete subsystem, from its sensor or actuator to its microcontroller. That gives everyone an equal share of hardware and firmware work, and each board can be built and tested on its own before integration.
- **A single Master makes the decisions.** Only the Master combines sensor data and decides when to drive or spray. This keeps the control logic in one place and makes the system easier to debug. It also matches our [software design](07-Software%20Proposal.md), where every board runs the same Read → Think → Output loop.
- **The same microcontroller everywhere.** Using the PIC18F57Q43 Curiosity Nano on every board means one toolchain and shared code, and boards can be swapped if one fails.
- **Separate UART links on standard connectors.** Giving each subsystem its own UART channel avoids bus conflicts between boards. Using the same 8-pin ribbon connector for every board keeps the wiring consistent and lets subsystems be unplugged and replaced easily.

## How the Block Diagram Meets Our Product Needs

| Product need (from [User Needs](04-%20User%20Needs%20and%20Benchmarking.md)) | Where it is handled in the block diagram |
| --- | --- |
| Detect and avoid obstacles (needs #1, #60) | The ToF LiDAR subsystem reports obstacle data to the Master. |
| Detect cliff edges to prevent fall-offs (need #65) | The Cliff subsystem's two TCRT5000 reflective IR sensors check for loss of ground on the left and right sides. |
| Accurate, controlled movement (needs #10, #21) | The Motor Driver controls the left and right motors independently for steering. |
| Mark the layout on the floor (needs #21, #23) | The Spray subsystem switches a 12 V solenoid valve with a MOSFET. A pull-down keeps the valve closed at reset. |
| Clear status and diagnostic feedback (needs #56, #58) | The Master's LCD shows status, and the dial gives the operator a simple input. |
| Easy to service and upgrade (needs #50, #70) | Modular boards on standard ribbon connectors can be unplugged and replaced. |
