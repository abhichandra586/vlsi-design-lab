# Experiment 2: NAND and NOR Gates

**Tools:** DSCH (schematic and logic simulation), Microwind (layout and transient analysis)
**Technology:** [fill in, e.g. 180 nm] | **Supply voltage (VDD):** 1.0 V

---

## Part A: 2-input NAND gate

### Aim
To design a 2-input CMOS NAND gate, verify its logic in DSCH, and study its
layout and transient response in Microwind.

### Circuit
The NAND gate has a pull-up network of two PMOS transistors in **parallel**
between VDD and the output, and a pull-down network of two NMOS transistors
in **series** between the output and ground. Input A drives one PMOS and one
NMOS gate, and input B drives the other pair.

- If either input is 0, at least one PMOS conducts and the output is pulled to VDD.
- Only when both inputs are 1 do both NMOS conduct, pulling the output to ground.

![NAND schematic](images/nand_schematic.png)

### Truth table
| A | B | Y = (A·B)' |
|---|---|------------|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Symbol
![NAND symbol](images/nand_symbol.png)

### Logic simulation (DSCH)
The timing diagram steps through all four input combinations. The output Y
goes low only when both A and B are high.

![NAND DSCH timing](images/nand_dsch_timing.png)

### Layout (Microwind)
Two vertical polysilicon gates, A and B, cross both the p-diffusion (top,
inside the n-well) and the n-diffusion (bottom). The PMOS pair shares its
outer contacts with VDD and the middle contact with the output Y. The NMOS
pair is stacked in series from Y down to Vss, with the middle diffusion node
shared between the two transistors.

![NAND layout](images/nand_layout.png)

### Transient analysis (Microwind)
![NAND transient](images/nand_transient.png)

With A switching every 100 ps and B every 200 ps, the output Y stays high
except in the windows where both inputs are high (about 300 to 400 ps and
700 to 800 ps), which matches the NAND truth table.

### Observations
- The output matches the truth table in both DSCH and Microwind.
- Y is pulled low only when both series NMOS transistors conduct.
- Small spikes appear on Y at the input edges, likely from coupling through
  the transistors' gate capacitances.
- The series NMOS stack is why NAND pull-down networks are usually sized wider
  than a single inverter NMOS to keep the pull-down speed comparable.


## Note
Only exported figures are included. The source files (.sch, .MSK) were not
saved from the lab machine.
