# Experiment 2b: NOR Gate

**Tools:** DSCH (schematic and logic simulation), Microwind (layout and transient analysis)
**Technology:** [fill in, e.g. 180 nm] | **Supply voltage (VDD):** 1.0 V

## Aim
To design a 2-input CMOS NOR gate, verify its logic in DSCH, and study its
layout and transient response in Microwind.

## Circuit
The NOR gate has a pull-up network of two PMOS transistors in **series**
between VDD and the output, and a pull-down network of two NMOS transistors
in **parallel** between the output and ground. This is the dual of the NAND
gate. Input A drives one PMOS and one NMOS gate, and input B drives the other pair.

- If either input is 1, at least one NMOS conducts and the output is pulled to ground.
- Only when both inputs are 0 do both PMOS conduct, pulling the output up to VDD.

![NOR schematic](images/nor_schematic.png)

### Truth table
| A | B | Y = (A+B)' |
|---|---|------------|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### Symbol
![NOR symbol](images/nor_symbol.png)

## Logic simulation (DSCH)
The output Y is high while both inputs are low, and goes low as soon as A
rises. It stays low when B then rises as well.

![NOR DSCH timing](images/nor_dsch_timing.png)

## Layout (Microwind)
Two vertical polysilicon gates, A and B, cross both diffusion regions. The
two PMOS transistors sit in the n-well at the top and are connected in
series. The two NMOS transistors at the bottom are connected in parallel,
with their outer contacts tied to Vss through metal and the shared middle
contact connected to the output Y.

![NOR layout](images/nor_layout.png)

## Transient analysis (Microwind)
![NOR transient](images/nor_transient.png)

With A switching every 100 ps and B every 200 ps, the output Y is high only
when both inputs are low (about 400 to 500 ps and 800 to 900 ps), and low in
all the other windows, which matches the NOR truth table.

| Delay | Value |
|-------|-------|
| Rising output (tPLH)  | about 5.3 to 7.5 ps |
| Falling output (tPHL) | about 1.8 to 2.8 ps |

## Observations
- The output matches the truth table in both DSCH and Microwind.
- The rising delay is about three times the falling delay. The slow edge is
  the pull-up, because two PMOS transistors are in series and PMOS carriers
  have lower mobility. This is the opposite of the NAND gate, where the
  series stack is on the NMOS side.
- At the start of the simulation, Y rises only to about 0.75 V before input A
  goes high, because the output is charging up through the series PMOS stack
  from its initial state.

## Note
Only exported figures are included. The source files (.sch, .MSK) were not
saved from the lab machine.
