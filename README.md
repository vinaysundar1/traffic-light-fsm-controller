# Traffic Light Controller Using a Finite State Machine

A hardware-based traffic signal controller designed using sequential logic, combinational logic, and a 555 timer. The system implements a **4-state finite state machine (FSM)** to control traffic signals at an intersection based on pedestrian requests.

The controller is built entirely using **74LS-series TTL logic ICs without a microcontroller**.

## Project Demonstrations

### 1. Full-Size Traffic Light Demonstration

https://github.com/user-attachments/assets/17294dea-c546-4f69-89ff-d0156cb15502
[▶ Watch Breadboard LED Demonstration](media/IMG_3878.mp4)


Demonstration of the completed controller operating a physical traffic light module. The circuit controls the main road and cross road signals through a 10-pin interface.

### 2. Breadboard LED Demonstration


https://github.com/user-attachments/assets/11e11fdd-4c65-47f2-b7e5-a7ad609f02c3
[▶ Watch Traffic Light Demonstration](media/IMG_5563(1).mp4)

Demonstration of the circuit controlling individual LEDs on a breadboard. This provides a closer view of the physical hardware implementation and traffic light sequencing.

## System Overview

The traffic signal controller uses a synchronous finite state machine with four states. Two D flip-flops store the current state while combinational logic determines the next state and corresponding traffic light outputs.

An LM555 timer generates periodic clock pulses to advance the FSM.

The controller remains in its default state with the main road green and cross road red until a pedestrian request is detected. Once triggered, the controller automatically executes the remaining traffic signal sequence before returning to the default state.

### Key Features

- Four-state FSM implemented using 74LS74 D flip-flops.
- Demand-driven operation controlled by a pedestrian button.
- Hardware clock generation using an LM555 timer.
- Combinational next-state and output decoding logic.
- Active-low TTL outputs for six traffic light signals.
- Separate reset switch for initializing the state machine.
- Physical implementation and testing using a breadboard and full-size traffic light module.

## Finite State Machine Design

### State Diagram

![Traffic Light FSM State Diagram](docs/state-diagram.png)

The FSM uses two state bits, Q1 and Q0, to represent four operating states.

| State | Q1 Q0 | Main Road | Cross Road |
|---|---|---|---|
| S0 | 00 | Green | Red |
| S1 | 01 | Amber | Red |
| S2 | 10 | Red | Green |
| S3 | 11 | Red | Amber |

### State Transitions

**S0 — Default State**

The main road remains green while the cross road stays red. The controller waits until the pedestrian button is pressed.

**S1 — Main Road Amber**

Once a pedestrian request is detected, the main road transitions to amber for approximately 4 seconds.

**S2 — Cross Road Green**

The main road turns red and the cross road turns green for approximately 4 seconds.

**S3 — Cross Road Amber**

The cross road transitions to amber for approximately 4 seconds before the controller returns to S0.

The state sequence is:

`S0 → S1 → S2 → S3 → S0`

## Hardware Architecture

The controller consists of four main subsystems.

### 1. Clock Generation

An LM555 timer operates in astable mode to generate a continuous clock signal.

The timing components are:

| Component | Value |
|---|---|
| R1 | 1 kΩ |
| R2 | 28 kΩ |
| C1 | 100 µF |

The approximate clock frequency is calculated using:

`f = 1.44 / ((R1 + 2R2) × C1)`

This produces a theoretical clock frequency of approximately **0.253 Hz**, corresponding to a period of **3.95 seconds**.

### 2. State Storage

A 74LS74 dual D-type flip-flop stores the FSM's current state.

- Q1 represents the most significant state bit.
- Q0 represents the least significant state bit.
- Both flip-flops share the LM555 clock.
- An active-low reset initializes both state bits to zero.

### 3. Next-State Logic

The next-state logic is implemented using XOR, OR, AND, and NOT gates.

The Boolean equations are:

**D1 = Q1 ⊕ Q0**

**D0 = Q0' · (Q1 + B)**

Where B represents the active-high pedestrian request signal.

These equations produce the required state transitions while allowing the controller to remain in S0 until a request is detected.

### 4. Traffic Light Output Logic

The traffic light outputs are generated through combinational logic using NAND and OR gates, along with complementary flip-flop outputs.

The traffic light module operates using active-low TTL logic:

- Logic LOW (0V): Light ON
- Logic HIGH (5V): Light OFF

The controller interfaces with the traffic light module through a 10-pin connector.

| Pin | Function |
|---|---|
| 1 | Ground |
| 2 | +5V Supply |
| 3 | Main Road Red |
| 4 | Cross Road Red |
| 5 | Main Road Amber |
| 6 | Cross Road Amber |
| 7 | Main Road Green |
| 8 | Cross Road Green |
| 9 | Pedestrian Button (Normally Open) |
| 10 | Pedestrian Button (Normally Closed) |

The normally open pedestrian button is used to initiate the state sequence.

## Components Used

| Component | Description |
|---|---|
| LM555 | Timer IC for clock generation |
| 74LS74 | Dual D-type flip-flop |
| 74LS86 | XOR logic |
| 74LS08 | AND logic |
| 74LS32 | OR logic |
| 74LS04 | NOT logic |
| 74LS00 | NAND logic |
| Resistors | Timing and pull-up circuits |
| Capacitors | Clock timing and stabilization |
| SPST Switch | Manual reset |
| Breadboard | Circuit assembly |
| Traffic Light Module | Physical output interface |

## Circuit Schematic

![Traffic Light Controller Schematic](docs/traffic-light-schematic.png)

The schematic was recreated in KiCad to document the complete hardware design, including the LM555 clock generator, flip-flop state storage, combinational logic, and traffic light connector.

## Hardware Implementation and Testing

The controller was assembled on a breadboard using 74LS-series logic ICs and a 5V power supply.

The circuit was tested using two output configurations.

**Breadboard LED Testing**

Individual LEDs were connected to the controller outputs to observe the state sequence and verify the operation of the logic circuitry.

**Traffic Light Module Testing**

The controller was connected to a physical traffic light module through its 10-pin interface. The demonstration shows the controller driving the traffic light outputs and cycling through the traffic signal sequence.

The testing process provided practical experience with digital circuit integration, signal verification, and troubleshooting physical hardware.

## Engineering Challenges and Lessons Learned

This project reinforced several important aspects of digital hardware engineering.

**Sequential Logic Design**

Converting the traffic light requirements into a finite state machine required identifying the operating states, deriving the next-state equations, and implementing them using physical logic gates.

**Hardware Integration**

The design required coordinating the LM555 clock, flip-flop outputs, combinational logic, and external traffic light interface.

**Testing and Debugging**

Working with physical circuitry required checking signal connections, verifying logic levels, and troubleshooting unexpected output behavior.

The project demonstrated the importance of validating a circuit beyond its theoretical design.

## Potential Improvements

Future improvements could include:

- Using a more accurate clock source for precise timing.
- Adding an all-red safety interval between conflicting traffic phases.
- Implementing a fail-safe recovery state following power interruptions.
- Adding automated verification of FSM transitions and output timing.
- Implementing the same state machine in an FPGA for comparison with the discrete logic design.

## Tools and Technologies

**Hardware:** 74LS TTL Logic, LM555 Timer, D Flip-Flops, Breadboard Prototyping

**Design:** KiCad, Boolean Algebra, Finite State Machines, Digital Logic Design

**Testing:** Digital Multimeter, Logic Probe, Hardware Debugging

## Project Background

Developed as part of **Digital Logic Design Laboratory (14:332:233)** at Rutgers University.

The project focuses on translating finite state machine theory into a functional physical circuit using discrete digital logic components.
