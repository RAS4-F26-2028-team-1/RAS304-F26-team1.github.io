---
title: Reflection
---

# Reflection

## Lessons Learned

These are the ten most important things our team learned while designing, building and integrating OpenField.

1. **Agree on the message format in writing before writing code.** The LiDAR-to-Master message changed several times, from a single `1`/`0` flag to `F,DDDD` to `F,DDDD,RRRR`, as we learned what the Master actually needed. Each change meant updating code on two boards. Writing the format down early, with an example message, would have saved those rounds. Designing the Master's parser to accept the shorter, older formats too kept the boards working together while the format changed.

2. **Confirm which pins are actually wired before debugging the code.** When we first connected the LiDAR board to the Master, the Master showed "NO SIGNAL" and zero messages, even though the LiDAR board was sending. The Master was listening on different pins than the ones the ribbon cable used. Checking the schematic and the physical wiring against the code would have found this immediately.

3. **Check the logic voltage of every board you connect.** Our boards do not all run at the same logic voltage: one Curiosity Nano reported 3.3 V and another 5.0 V. A signal that is a solid "high" on one board can be marginal on another. We made the links work across voltages by using open-drain outputs with pull-ups and TTL input thresholds, but it is much easier to plan for this from the start.

4. **Build diagnostics into the product.** The problem in lesson 2 was solved by adding one line to the Master's LCD that shows the level of each receive pin and a count of raw bytes received. It showed right away that the data was arriving on a different pin. Status LEDs that flash on each message (like a hard-drive light) also made it obvious, without a laptop, whether each board was alive.

5. **Design every link so that "no signal" means "stop".** A broken wire, an unplugged cable and a crashed board should all lead to the safe state. The LiDAR board reports an obstacle if its sensor stops sending, the Master stops the robot if the LiDAR board goes quiet for 1 second, and the Motor Driver only drives while the Master's signal keeps toggling. A plain high/low "drive" wire would keep the motors running if it got stuck high.

6. **Test each subsystem on its own before testing the whole system.** When the motors barely moved during integration, it was not clear whether the cause was the Master's signal, the Motor Driver code or the motor power. A stand-alone motor test that switches the outputs on directly, with no Master involved, separates those causes. Every board should have a test mode like this.

7. **Do the power and heat math early.** A linear regulator turns all of the extra input voltage into heat. On the LiDAR board, the LM7805 gives off about 2.7 W at the measured load from a 12.6 V battery, and gets very hot even with a heatsink. Calculating (V<sub>in</sub> − V<sub>out</sub>) × I during component selection shows this before the board is built, when a switching regulator or a lower input voltage is still an easy change.

8. **Check footprints against the real part before ordering the PCB.** The Curiosity Nano footprint on the LiDAR board was not a perfect match for the real board. Printing the layout at 1:1 scale and pressing the real parts onto the paper is a quick check that catches footprint mistakes before they are made in copper.

9. **Choose LED resistors for visibility, not maximum brightness.** The LEDs on the LiDAR board were so bright with the original resistor values that they had to be dimmed in software. Modern LEDs are clearly visible at well under 1 mA, so higher resistor values save power and avoid extra code.

10. **Keep time-critical code out of loops that can wait.** The Master's menu code waits while a button is held and during its LED test. If the drive signal and the lost-board timeout had been in that same loop, a held button could have stopped the robot or hidden a lost board. Moving them into a 1 ms timer interrupt kept them running no matter what the menus were doing.

## Recommendations for Future Students

1. **Start integrating your boards as early as possible.** Connect two boards with even a simple test message as soon as both can talk. The hardest problems we hit, such as wrong pins, mismatched logic voltages and changing message formats, only appeared when two boards were connected, not when each board was tested alone.

2. **Write a one-page interface document for every link between boards.** List the pins, the baud rate, the logic voltage, the exact message format with an example, and what each board does if the link is lost. Have both board owners agree to it before either one writes code.

3. **Give every board a stand-alone test mode and status LEDs.** A test that runs the sensor or actuator without the rest of the system, plus an LED that shows the board is alive and receiving data, turns "it doesn't work" into a specific problem you can fix.

4. **Measure with a multimeter before blaming the code.** Check the supply voltage, the logic level of each signal and which pin it actually reaches. Several of our problems that looked like software were really wiring, pin assignments or power.

5. **Run the PCB design checks (DRC and JLCDFM) and a 1:1 paper print well before the order deadline.** Our DFM check caught test-point spacing that had to be moved before ordering, and a paper print would have caught a footprint that didn't fit. Leave time to fix what these checks find.
