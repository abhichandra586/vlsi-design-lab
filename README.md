# VLSI Design Lab

Experiments from my VLSI Design Lab (B.Tech ECE), done with DSCH and Microwind.
Each experiment goes from schematic and logic simulation to transistor-level
layout and timing analysis, so the same circuit is studied at the logic,
circuit and layout levels.

## Experiments

| #   | Experiment                         | Status      |
|-----|------------------------------------|-------------|
| 01  | [CMOS Inverter](01-cmos-inverter)  | Done        |
| 02a | [NAND gate](02a-nand-gate)         | Done        |
| 02b | [NOR gate](02b-nor-gate)           | Done        |
| 03  | XOR and XNOR gates                 | Coming soon |
| 04  | AOI / OAI logic                    | Coming soon |
| 05  | Full adder                         | Coming soon |
| 06  | Full subtractor                    | Coming soon |
| 07  | Decoder (2x4, 3x8)                 | Coming soon |
| 08  | SR and D latch                     | Coming soon |
| 09  | 3-bit asynchronous counter         | Coming soon |
| 10  | SRAM cell                          | Coming soon |
| 11  | NMOS and PMOS characteristics      | Coming soon |
| 12  | Common source amplifier            | Coming soon |
| 13  | Common drain amplifier             | Coming soon |

## Tools

- **DSCH:** schematic entry and logic simulation
- **Microwind:** layout, transient and DC analysis
- **Technology:** [fill in, e.g. 180 nm]

## Repository structure

```
vlsi-design-lab/
├── README.md
├── 01-cmos-inverter/
│   ├── README.md
│   └── images/
├── 02a-nand-gate/
│   ├── README.md
│   └── images/
├── 02b-nor-gate/
│   ├── README.md
│   └── images/
└── ...
```

Each experiment folder contains a README with the circuit, simulation
results and observations, and an `images/` folder with the schematic,
waveforms and layout screenshots.

## What each experiment covers

1. **Schematic and logic simulation** in DSCH, with truth table and timing diagram
2. **Layout** in Microwind (polysilicon, diffusion, metal, wells)
3. **Transient analysis** for propagation delays
4. **DC analysis** where applicable, such as the inverter voltage transfer curve

## Notes

- Results are from my own lab sessions. Delay values are read from Microwind
  simulation plots and depend on the technology file and transistor sizes used.
- Source files (.sch, .MSK) are included only for experiments where I saved them.
  Otherwise only exported figures are provided.

## Author

Abhi Chandra B

GitHub: [abhichandra586](https://github.com/abhichandra586)
