---
title: "Bruin Supermileage: Regenerative Brake Chopper Board"
summary: "Design of a hysteretic brake chopper board that limits DC-bus overvoltage on Bruin Supermileage's hydrogen fuel-cell vehicle. Schematic and simulation stage."
date: 2026-06-01
org: "UCLA Bruin Racing, Bruin Supermileage"
tags: ["Altium", "LTspice", "PSpice", "Power Electronics", "Analog Design", "Gate Drive"]
order: 1.5
image: "/images/projects/bruin-supermileage-brake-chopper/top-level.png"
---

[![Bus voltage feeds the control stage, which drives the power switch](/images/projects/bruin-supermileage-brake-chopper/top-level.png)](/images/projects/bruin-supermileage-brake-chopper/top-level.png)

## Project Overview

**Role:** Powertrain Power Electronics Engineer · June 2026 to present

During regenerative braking, our motor sends energy back to the DC bus. Once the supercapacitors are full, that energy can raise the bus voltage enough to damage the motor controller. I designed the brake chopper as a last line of protection. It switches an external resistor across the bus so excess energy can dissipate as heat.

**My contribution:** I own the requirements, component selection, control and power schematics, and circuit simulation. I’m working on the thermal model before starting PCB layout.

## Technical Specifications

- Status: schematic design and simulation in Altium, LTspice, and PSpice
- Nominal bus: 48 V
- Switching targets: on above 58 V, off below 57 V
- Worst-case design point: 70 V and 70 A
- External resistor target: approximately 1 Ω, sized for 5 kW
- Power switch: IAUA210N10S5N024, a 100 V N-channel MOSFET
- Gate driver: UCC27511A-Q1 on the 12 V auxiliary rail
- Sensing: resistor divider, TLV9061S buffer, and TLV3214 hysteresis stage
- Intended default state: off

## Design Decisions

- **Size the resistor for the worst case.** My early power-stage diagram used a 3.6 kW target. At 70 V and 70 A, the resistor would absorb 4.9 kW. That calculation moved my target to 5 kW and the load resistance to about 1 Ω.
- **Keep the heat off the board.** The PCB carries the switch and high-current connections. The braking resistor sits off-board so I can size and cool it separately.
- Leave room for ripple. With a single threshold, a small change in bus voltage could switch the resistor in and out repeatedly. The 1 V hysteresis band lets the circuit hold its previous state between thresholds.

[![Early power-stage block diagram showing the MOSFET and the original 3.6 kW resistor-bank concept](/images/projects/bruin-supermileage-brake-chopper/power-stage.png)](/images/projects/bruin-supermileage-brake-chopper/power-stage.png)

*Early power-stage concept. The resistor network shown here predates the 5 kW target.*

## Process & Challenges

Missing vendor models and convergence errors made the first simulation runs difficult to interpret. I worked through those issues before using the waveforms to judge switching behavior.

One change came from checking the MOSFET’s on-resistance specification. It assumes a 10 V gate drive. **I moved the driver supply from 5 V to 12 V** to give the gate enough voltage to turn the switch fully on. The sensing and threshold circuits still use 5 V.

[![Early control diagram tracing the divider, unity-gain buffer, hysteresis stage, and gate driver](/images/projects/bruin-supermileage-brake-chopper/control-stage.png)](/images/projects/bruin-supermileage-brake-chopper/control-stage.png)

*The control diagram shows the signal path. The schematics below show the revised auxiliary supply.*

## Schematic Implementation

**Bus Voltage Sensing**

- A 137 kΩ and 10 kΩ divider scales the bus voltage down to about 3.95 V at the 58 V turn-on target.
- I wired the TLV9061S as a voltage follower so the next stage can read the divider without appreciably loading it.

[![Altium schematic of the bus divider and TLV9061S voltage follower](/images/projects/bruin-supermileage-brake-chopper/sense.png)](/images/projects/bruin-supermileage-brake-chopper/sense.png)

**Hysteresis Comparator and Reference**

- The TLV3214 compares the buffered bus signal with a threshold set by a resistor network.
- Positive feedback shifts that threshold after each transition. At 57.5 V, for example, the chopper should stay on if the bus just fell from 59 V, and stay off if it just rose from 56 V.

[![Altium hysteresis circuit with feedback from the output to the threshold divider](/images/projects/bruin-supermileage-brake-chopper/thresholds.png)](/images/projects/bruin-supermileage-brake-chopper/thresholds.png)

**Gate Driver**

- I used the UCC27511A-Q1’s separate source and sink outputs with a 10 Ω turn-on resistor and a 4.7 Ω turn-off resistor.
- A 10 kΩ pull-up on the inverting input requests an off state if the comparator releases the line while the supplies are present. Startup and supply-loss behavior still need testing.

[![Gate driver with a 12 V supply, inverting-input pull-up, and separate gate resistors](/images/projects/bruin-supermileage-brake-chopper/driver.png)](/images/projects/bruin-supermileage-brake-chopper/driver.png)

**Power Stage and Auxiliary Supply**

- The IAUA210N10S5N024 switches the low side of the external resistor. A gate-to-source pull-down discharges the gate when it is undriven.
- The auxiliary schematic includes a 12 V DC-DC converter and a 5 V regulator for the control circuitry.

[![Power schematic showing the low-side MOSFET and gate pull-down](/images/projects/bruin-supermileage-brake-chopper/switch.png)](/images/projects/bruin-supermileage-brake-chopper/switch.png)

[![Auxiliary schematic showing the 12 V converter and 5 V regulator](/images/projects/bruin-supermileage-brake-chopper/supply.png)](/images/projects/bruin-supermileage-brake-chopper/supply.png)

## Simulation & Validation

**What I simulated**

I used a bus-voltage sequence of 56, 59, 57.5, 56, and 57.5 V to exercise both thresholds. Approaching 57.5 V from each direction checks whether the circuit remembers its previous state. I also simulated the gate drive and power switch together.

[![Simulated bus voltage in green on the left axis and MOSFET current pulses in blue on the right axis](/images/projects/bruin-supermileage-brake-chopper/switching-simulation.png)](/images/projects/bruin-supermileage-brake-chopper/switching-simulation.png)

*Combined switching simulation. The green bus-voltage trace falls during each blue current pulse. After the bus drops below the turn-off threshold, the later rise into the hysteresis band produces no new pulse.*

**Limitations**

These waveforms come from circuit models. Wiring inductance, component tolerances, and heat buildup can change how the hardware behaves. I haven’t laid out, fabricated, or bench-tested the board yet.

## Next Steps

- Finish the MOSFET and resistor thermal model and use it to size the heatsinking.
- Lay out the PCB with the sensing and comparator circuits away from the high-current switching loop.
- Fabricate the board and check the thresholds, startup behavior, and temperature rise in staged bench tests before vehicle integration.
