# Amplifier Design Project
**Toronto Metropolitan University**  
**Course:** ELE404 – Electric Networks
**Project Duration:** 3 Weeks  
**Individual Project**

This project programs an Eebot robot with a navigation system to move through a maze, performing functions such as moving forwards, backwards, reverse, and turning. 

## Overview
This project involves the design, analysis, and simulation of a three-stage BJT amplifier using the 2N3904 transistor. The amplifier was designed in a CE–CE–CC configuration to meet specific performance requirements such as voltage gain, input resistance, and frequency response.

The design demonstrates skills in circuit design, hardware verification, simulation, and problem-solving within a fast-paced, constraint-driven environment.

## Design Constraints
The amplifier was designed to satisfy the following requirements:
- Power supply: +10 V
- Quiescent current: ≤ 10 mA
- No-load gain: 50 V/V ± 10%
- Loaded gain (1 kΩ): ≥ 90% of no-load gain
- Voltage swing: ≥ 8 Vpp (no-load), ≥ 4 Vpp (loaded)
- Input resistance: ≥ 20 kΩ
- Frequency response: 20 Hz – 50 kHz (−3 dB)
- Max stages: 3 BJTs

## Circuit Configuration
- Stage 1 (CE): High input resistance and initial amplification.
- Stage 2 (CE): Additional gain to reach required 50 V/V.
- Stage 3 (CC): Impedance matching and stable output delivery.

Note: Resistors were selected from the E24 standard series, and capacitors from the lab kit selection (0.1 µF – 220 µF).

## Simulation & Results
- Quiescent Current: 4.323 mA (within limit)
- No-load Gain: 49.63 V/V (~1.6% error)
- Loaded Gain: 49.77 V/V (~4.4% margin above requirement)
- No-load Swing: 4.793 Vpp (lower than target 8 Vpp)
- Loaded Swing: 4.356 Vpp (meets requirement ≥ 4 Vpp)
- Input Resistance: ~32.2 kΩ (> 20 kΩ requirement)

Most requirements were satisfied, with small deviations in maximum swing likely due to component value selection and circuit configuration limitations.

## Tools
- 2N3904 BJT transistor
- MultiSIM
- Oscilloscope & Multimeter (simulation equivalents)
- Circuit analysis techniques (biasing, small-signal, frequency response)



