# Experiment 1: CMOS Inverter

**Tools:** DSCH (schematic and logic simulation), Microwind (layout and analog simulation)
**Technology:** [fill in, e.g. 180 nm] | **Supply voltage (VDD):** 1.0 V

## Aim
To design a CMOS inverter, verify its logic behavior in DSCH, and study its
layout, transient response and DC transfer characteristic in Microwind.

## Circuit
The inverter uses one PMOS transistor connected to VDD (pull-up) and one NMOS
transistor connected to ground (pull-down). Both gates are tied to the input
and both drains are tied together to form the output.

- Input low: PMOS on, NMOS off, output pulled up to VDD (logic 1)
- Input high: NMOS on, PMOS off, output pulled down to ground (logic 0)

![Schematic](images/inverter_schematic.png)

### Truth table
| Input | Output |
|-------|--------|
| 0     | 1      |
| 1     | 0      |

### Symbol
![Symbol](images/inverter_symbol.png)

## Logic simulation (DSCH)
The timing diagram confirms inversion: the output goes low when the input goes high.

![DSCH timing](images/inverter_dsch_timing.png)

## Layout (Microwind)
The polysilicon gate is shared by both transistors. The NMOS (n+ diffusion)
connects to Vss, the PMOS (p+ diffusion inside an n-well) connects to Vdd,
and the two drains are joined by metal to the output Y.

![Layout](images/inverter_layout.png)

## Transient analysis (Microwind)
![Transient](images/inverter_transient.png)

The output is the inverse of the input at every transition.

| Delay | Value |
|-------|-------|
| Falling output (tPHL) | about 1.2 to 1.3 ps |
| Rising output (tPLH)  | about 2.4 to 2.5 ps |

## DC analysis: voltage transfer characteristic
![VTC](images/inverter_vtc.png)

The output stays at 1.0 V for low inputs, falls sharply around an input of
about 0.45 V, and reaches 0 V for high inputs. The switching threshold
(where Vout = Vin) is about **0.45 V**.

## Observations
- The inverter swings fully between 0 V and VDD, so logic levels are restored cleanly.
- The rising delay is about twice the falling delay. The PMOS has lower carrier
  mobility than the NMOS, so with similar sizes the pull-up is slower.
- The switching threshold of about 0.45 V is slightly below VDD/2, which is
  consistent with the stronger NMOS.
- Small spikes appear on the output at the input edges, likely from coupling
  through the transistors' gate capacitances.

## Note
Only exported figures are included. The source files (.sch, .MSK) were not
saved from the lab machine.
