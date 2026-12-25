# Audio Signal Generator

![Audio Signal Generator project banner](images/project-banner.png)

An analog audio-signal generator developed as an **Electronic Circuits** academic project at **Nirma University, Institute of Technology** (Academic Year 2025–26).

The prototype uses an operational-amplifier stage and an RC network to produce a periodic output waveform. The hardware was assembled on a general-purpose prototyping board and the output was observed using a digital oscilloscope.

## Project at a glance

- **Domain:** Analog Electronics
- **Core concepts:** Oscillation, feedback, RC networks and waveform observation
- **Implementation:** Through-hole components on a general-purpose board
- **Test equipment:** Digital oscilloscope
- **Project type:** Academic hardware project

## Hardware overview

![Circuit schematic](circuit/circuit-diagram.jpg)

The circuit schematic in the original project material identifies the amplifier as a **TLC271**. The report text elsewhere refers to an **IC 741**. This discrepancy is intentionally documented and must be checked against the physical component before treating the exact IC designation as final.

## Working principle

The circuit uses an amplifier with a frequency-selective RC feedback network. When the loop satisfies the required gain and phase conditions, the feedback sustains oscillation. The resistor and capacitor values determine the frequency behaviour; the amplifier and associated nonlinear/stabilizing elements affect practical amplitude.

See [Working Principle](docs/working-principle.md) for a concise explanation.

## Components

The project report lists:
- Operational amplifier (IC designation requires verification; see note above)
- Resistors
- Capacitors
- Diodes
- Potentiometer
- 9 V DC supply

See [Components](docs/components.md).

## Hardware implementation

![Physical prototype](hardware/hardware-implementation.jpg)

The circuit was assembled on a general-purpose board. The photograph above is taken from the submitted project material.

## Observed output

![Oscilloscope waveform](results/oscilloscope-output.jpg)

The report includes an oscilloscope photograph showing a periodic, approximately sinusoidal waveform. Numerical frequency, amplitude and distortion measurements were not recorded in the material available for this repository, so no numerical performance claim is made.

See [Waveform Analysis](results/waveform-analysis.md).

## Applications

Audio-frequency signal sources can be useful for:
- Basic testing and troubleshooting of audio circuits
- Demonstrating oscillator and feedback behaviour
- Laboratory experiments involving analog signals
- Introductory signal-conditioning experiments

## Limitations

- The exact amplifier IC designation is inconsistent between the report text and schematic.
- No calibrated frequency or amplitude measurements are provided.
- Frequency stability, amplitude stability and distortion were not quantified.
- The available evidence shows a prototype and oscilloscope observation, not a complete characterization across operating conditions.

## Future improvements

1. Confirm the installed op-amp part number and update the schematic/documentation.
2. Measure output frequency and peak-to-peak amplitude with calibrated instruments.
3. Compare measured frequency against calculations and simulation.
4. Characterize waveform distortion and frequency stability over time.
5. Add a documented frequency-adjustment range if the circuit supports it.

## License

No reuse license has been selected yet. Confirm the contributors’ preferred licensing terms before publishing this repository for reuse.

## Academic credit

Developed as an **Electronic Circuits** academic project at **Nirma University, Institute of Technology**, Academic Year **2025–26**.

**Project contributors:** Krishna Patel and Herin Mandora.

---

*This repository is an engineering-oriented presentation of the project. It does not include the original academic report PDF.*
