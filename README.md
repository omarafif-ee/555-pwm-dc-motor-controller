# 555-Timer PWM DC Motor Speed Controller (In-House PCB)

A single-layer, through-hole PWM speed controller for a 5 V brushed DC motor, based on a reference circuit by [The Engineering Mindset](https://www.youtube.com/watch?v=UPTU6nYSaMo). The goal of this project was to adapt the layout for in-house fabrication, build the board from scratch, and validate its performance on the bench.

<p align="center">
  <img src="Media/pcb_top.jpg" alt="Top View of Assembled PCB" width="450">
</p>

## Demo


https://github.com/user-attachments/assets/6563bcc9-bc9b-4a47-a798-f1afa58e3238


[Watch Bench Test Demo Video](https://youtu.be/c_K5qoaY2b8)

## Design Modifications & Circuit Overview
While the core schematic follows the reference tutorial, several modifications were made for 5 V operation and cleaner single-sided manufacturing:
- **Added Decoupling:** Included a decoupling capacitor across the NE555 supply rail to reduce switching noise.
- **Logic-Level Gate Drive:** Used an **IRLZ44N** logic-level N-channel MOSFET with a 100 Ω series gate resistor (`R1`) and a 10 kΩ pull-down resistor (`R2`) so the gate receives full drive voltage at 5 V.
- **Single-Layer Optimization:** Reworked component placement and manual routing so the entire board fits cleanly on a single copper layer without jumpers.

### How It Works
The NE555 timer (`U1`) operates in an astable PWM configuration, switching Q1 (`IRLZ44N`) on and off at roughly 1.4 kHz. Two steering diodes (`D2`, `D3`) split the charging and discharging paths of timing capacitor `C1` across opposite sides of the 100 kΩ potentiometer (`RV1`). Turning the trimmer shifts resistance between the two paths, varying the PWM duty cycle—and therefore the motor's average voltage and speed—while keeping the switching frequency roughly constant. A flyback diode (`D1`) across the motor terminals (`J1`) provides a safe recirculation path for inductive energy when the MOSFET turns off.

### Trade-offs & Motivation
This topology is simple, inexpensive, and requires no microcontroller. However, it is strictly unidirectional and lacks closed-loop speed feedback, current sensing, overcurrent protection, and active braking. Building and testing this board serves as a practical fabrication baseline before moving on to more robust, microcontroller-driven H-bridge motor drivers.

## Schematic & PCB Layout
<p align="center">
  <img src="Media/schematic.png" alt="Schematic" width="600">
</p>

<p align="center">
  <img src="Media/kicad_layout.png" alt="KiCad PCB Layout" width="400">
</p>

## Key Components
- **U1:** NE555 Timer IC (with DIP socket)
- **Q1:** IRLZ44N Logic-Level N-Channel MOSFET (TO-220)
- **RV1:** 100 kΩ 25-turn trimmer potentiometer (`3296W`)
- **D1:** Flyback diode (`1N4007`)
- **D2, D3:** Signal steering diodes (`1N4148`)
- **R1 / R2:** 100 Ω series gate resistor / 10 kΩ gate pull-down resistor
- **SW1:** Latching power switch

## PCB Design & Fabrication
The PCB was designed in KiCad and fabricated in-house by laser-etching a single-layer copper-clad board with a 30W fiber laser engraver. UV-curable solder mask was applied afterward to insulate the copper and prevent oxidation.

- **Trace Widths:** Power-carrying traces were routed at 1.5 mm to handle motor current with minimal resistive voltage drop and heat buildup, while low-current logic and timing traces use 0.5 mm.
- **Ground Plane:** A continuous copper pour covers the remaining board area to provide a short, low-impedance return path, improve heat dissipation, and reduce the amount of copper the laser needs to ablate.
- **Thermal Reliefs:** Ground-connected pads use thermal reliefs so the large copper pour does not act as a heatsink during assembly, making hand-soldering easier and preventing cold solder joints.

<p align="center">
  <img src="Media/pcb_bottom.jpg" alt="Bottom Copper & Soldering" width="400">
</p>

## Results
- **Supply Voltage:** 5.7 V DC
- **Gate Drive Voltage (`U1` Pin 3):** 3.7 V
- **Peak Motor Current:** 0.45 A (varies smoothly with `RV1` position)
- **Functional Verification:** Latching `SW1` cleanly enables and disables the motor, and turning `RV1` adjusts rotational speed smoothly in both directions.

## References
- Reference circuit & tutorial: *Motor speed controller tutorial - PWM how to build* by **The Engineering Mindset** — https://www.youtube.com/watch?v=UPTU6nYSaMo
