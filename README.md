# Pedestrian Traffic Light FSM

A finite state machine that controls a one-direction pedestrian crosswalk. By default it runs a green-yellow-red cycle for cars. When a pedestrian presses the request button, the FSM inserts a walk phase and a flashing clearance phase into the red light before returning to green.

Designed and simulated in Logisim, then built on a breadboard from TI 74-series logic chips.

*Team project with Alex Htutt and Milind Gupta for Computer Components & Operations (ECSE 2610) Spring 2026.*

<img src="media/breadboard.jpg" width="520" alt="Breadboard build with 74-series logic chips and seven-segment display">

## States

| State | Light | Walk display | Length |
| --- | --- | --- | --- |
| S0 | Green | Off | 10 s |
| S1 | Yellow | Off | 2 s |
| S2 | Red | Off | 10 s |
| S3 | Red | Solid (walk) | 2 s |
| S4 | Red | Flashing (finish crossing) | 10 s |

After yellow, the FSM goes to S3 if the button was pressed, otherwise to S2. A latch holds the button press, so a press at any point during green or yellow is honored even if the button is released early.

<img src="media/state_diagram.jpg" width="480" alt="Hand-drawn state diagram">

## Design

- **State register:** three bits in a 74175 D flip-flop, decoded to one line per state with a 74138. The three unused encodings are don't-cares, which simplified the next-state logic.
- **Timers:** two 74163 counters, one for the 10 s phases and one for the 2 s phases, clocked at 1 Hz. Each state only checks one timer flag, which keeps the next-state logic small.
- **Logic:** next-state, timer reset, and output logic built from 7404, 7408, 7411, and 7432 gates.
- **Display:** all segments solid during S3 and flashing during S4. This replaced an earlier BCD countdown and cut the display driver from eight chips to two gates.

<img src="media/logisim_schematic.png" width="700" alt="Logisim schematic built from 74-series chip models">


## Opening the Files

Open `traffic_light.circ` in [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution). Click the `PB` input to request a crossing and enable the clock (Simulate > Auto-Tick Enabled).