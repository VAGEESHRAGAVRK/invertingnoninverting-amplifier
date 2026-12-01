# Inverting, Non-Inverting and Differential Amplifiers

## LTspice Simulation and Hardware Implementation

### Project Overview

This project demonstrates three basic operational-amplifier (op-amp)
circuits:

1.  Inverting amplifier
2.  Non-inverting amplifier
3.  Differential amplifier (difference amplifier)

Each circuit is designed, simulated in **LTspice**, and implemented
using a physical op-amp circuit. The purpose is to compare the
theoretical gain, simulated output, and measured hardware output.

------------------------------------------------------------------------

## 1. Objectives

-   Understand the operation of inverting, non-inverting and
    differential amplifiers.
-   Design each circuit using standard resistor values.
-   Simulate the circuits in LTspice and observe their input and output
    waveforms.
-   Assemble and test the circuits on a breadboard.
-   Compare theoretical, simulated and practical voltage gains.

## 2. Components and Software

### Software

-   LTspice (for schematic capture and circuit simulation)

### Hardware

-   Operational amplifier: **µA741 / LM741** (one IC per circuit)
-   Regulated dual DC supply: **+12 V and −12 V**
-   Breadboard and connecting wires
-   Resistors:
    -   10 kΩ
    -   20 kΩ
    -   30 kΩ
    -   100 kΩ
-   Function generator or a low-voltage signal source
-   Digital multimeter
-   Oscilloscope (recommended)
-   100 nF supply-decoupling capacitors (recommended)

> **Important:** Use a dual supply for the 741 circuit and connect the
> supply ground, input-source ground and measuring-instrument ground
> together. Check the exact pinout and supply limits in the datasheet
> for the op-amp you use. Do not connect an output directly to a supply
> rail.

------------------------------------------------------------------------

## 3. Circuit 1: Inverting Amplifier

### Principle

The input signal is applied to the inverting terminal through an input
resistor. The non-inverting terminal is connected to ground. A feedback
resistor connects the output to the inverting terminal. The output is
amplified and inverted by 180°.

### Design

-   Op-amp: µA741
-   Input resistor, (R\_{in}): 10 kΩ
-   Feedback resistor, (R_f): 20 kΩ
-   Non-inverting input: Ground
-   Input signal: 0.5 V peak sine wave, 1 kHz (initial test setting)

### Gain Equation

\[ A_v = `\frac{V_{out}}{V_{in}}`{=tex} = -`\frac{R_f}{R_{in}}`{=tex} \]

\[ A_v = -`\frac{20\,k\Omega}{10\,k\Omega}`{=tex} = -2 \]

For an input of 0.5 V peak, the ideal output is approximately 1 V peak,
inverted, provided the op-amp remains within its output-swing limits.

### LTspice Procedure

1.  Open LTspice and create a new schematic.
2.  Place an op-amp model, two resistors, a voltage source and ground.
3.  Connect the input source through 10 kΩ to the inverting input.
4.  Connect 20 kΩ from the output to the inverting input.
5.  Connect the non-inverting input to ground.
6.  Power the op-amp model using suitable positive and negative supply
    rails if required by that model.
7.  Set the input source to a 1 kHz sine wave with 0.5 V peak.
8.  Add a transient analysis command, for example `.tran 0 5m`.
9.  Run the simulation and plot both input and output voltages.

### Expected Result

The output sine wave should have approximately twice the input amplitude
and be 180° out of phase with the input.

------------------------------------------------------------------------

## 4. Circuit 2: Non-Inverting Amplifier

### Principle

The input signal is applied to the non-inverting terminal. A resistor
divider connected between the output and ground provides negative
feedback to the inverting terminal. The output is in phase with the
input.

### Design

-   Op-amp: µA741
-   Feedback resistor, (R_f): 20 kΩ
-   Ground resistor, (R_1): 10 kΩ
-   Input signal: 0.5 V peak sine wave, 1 kHz

### Gain Equation

\[ A_v = 1 + `\frac{R_f}{R_1}`{=tex} \]

\[ A_v = 1 + `\frac{20\,k\Omega}{10\,k\Omega}`{=tex} = 3 \]

For an input of 0.5 V peak, the ideal output is approximately 1.5 V
peak, in phase with the input, provided the op-amp remains in its linear
operating range.

### LTspice Procedure

1.  Create a new schematic and place the op-amp, two resistors, source
    and ground.
2.  Apply the input signal to the non-inverting (+) input.
3.  Connect 20 kΩ from the output to the inverting (−) input.
4.  Connect 10 kΩ from the inverting input to ground.
5.  Connect the required positive and negative supply rails to the
    op-amp model.
6.  Set the input to a 1 kHz sine wave with 0.5 V peak.
7.  Add `.tran 0 5m`, run the simulation and plot input and output.

### Expected Result

The output should be approximately three times the input amplitude and
in phase with it.

------------------------------------------------------------------------

## 5. Circuit 3: Differential Amplifier

### Principle

A differential amplifier amplifies the voltage difference between two
input signals while rejecting the voltage common to both inputs. With
matched resistor ratios, its output is:

\[ V\_{out} = `\frac{R_2}{R_1}`{=tex}(V_2 - V_1) \]

The resistor ratio on the inverting side must match the ratio on the
non-inverting side for good common-mode rejection.

### Design

Use the following matched resistor values: - (R_1 = 10,k`\Omega`{=tex}):
from (V_1) to the inverting input - (R_2 = 20,k`\Omega`{=tex}): feedback
from output to the inverting input - (R_3 = 10,k`\Omega`{=tex}): from
(V_2) to the non-inverting input - (R_4 = 20,k`\Omega`{=tex}): from the
non-inverting input to ground

The ratios satisfy (R_2/R_1 = R_4/R_3 = 2).

### Gain Equation

\[ V\_{out} = 2(V_2 - V_1) \]

For example, if (V_2 = 0.4,V) and (V_1 = 0.1,V):

\[ V\_{out} = 2(0.4 - 0.1) = 0.6,V \]

### LTspice Procedure

1.  Place an op-amp, four resistors, two input voltage sources and
    ground.
2.  Connect (V_1) through 10 kΩ to the inverting input.
3.  Connect 20 kΩ from the output to the inverting input.
4.  Connect (V_2) through 10 kΩ to the non-inverting input.
5.  Connect 20 kΩ from the non-inverting input to ground.
6.  Power the op-amp model with suitable positive and negative rails.
7.  Apply the two input voltages and run an operating-point or transient
    simulation.
8.  Plot (V_1), (V_2) and (V\_{out}). Check that the output follows
    (2(V_2-V_1)).

### Expected Result

The output is proportional to the difference between the two input
voltages. If both inputs are equal, the ideal output is zero.

------------------------------------------------------------------------

## 6. Hardware Implementation

### General Procedure

1.  Switch OFF the power supply before wiring.
2.  Insert the op-amp IC into the breadboard.
3.  For a µA741 in an 8-pin DIP package, the usual pin functions are:
    -   Pin 2: Inverting input (−)
    -   Pin 3: Non-inverting input (+)
    -   Pin 4: Negative supply (−V)
    -   Pin 6: Output
    -   Pin 7: Positive supply (+V)
    -   Pins 1 and 5: Offset null (leave unconnected for these basic
        tests)
    -   Pin 8: No connection
4.  Connect +12 V to pin 7 and −12 V to pin 4, subject to the exact
    device datasheet.
5.  Connect the common 0 V ground reference.
6.  Build the selected amplifier using the resistor connections and
    values listed in its design section.
7.  Apply a small input signal, such as a 1 kHz sine wave. Start with a
    low amplitude.
8.  Measure the input and output using an oscilloscope or multimeter.
9.  Record the measured values and compare them with the theoretical and
    simulated results.
10. Turn OFF the supply before changing circuit connections.

> **Hardware note:** The LM741 is not a rail-to-rail op-amp and is not
> suitable for every low-voltage or single-supply application. Keep the
> input and output within the datasheet limits. Use 1% resistors,
> especially for the differential amplifier, to improve accuracy and
> common-mode rejection. Add a 100 nF bypass capacitor close to each
> supply pin if available.

### Circuit-Specific Wiring Summary

**Inverting amplifier** - Ground the non-inverting input (pin 3). -
Connect the signal source through 10 kΩ to the inverting input (pin
2). - Connect 20 kΩ from output (pin 6) to pin 2.

**Non-inverting amplifier** - Connect the signal source to the
non-inverting input (pin 3). - Connect 20 kΩ from output (pin 6) to the
inverting input (pin 2). - Connect 10 kΩ from pin 2 to ground.

**Differential amplifier** - Connect (V_1) through 10 kΩ to pin 2. -
Connect 20 kΩ from pin 6 to pin 2. - Connect (V_2) through 10 kΩ to pin
3. - Connect 20 kΩ from pin 3 to ground.

------------------------------------------------------------------------

## 7. Observation Table

Fill in the measured values after completing the simulation and hardware
tests.

  Amplifier              Theoretical gain   LTspice gain   Hardware gain
  --------------- ----------------------- -------------- ---------------
  Inverting                            −2   \_\_\_\_\_\_    \_\_\_\_\_\_
  Non-inverting                        +3   \_\_\_\_\_\_    \_\_\_\_\_\_
  Differential      2 (differential gain)   \_\_\_\_\_\_    \_\_\_\_\_\_

Calculate measured gain using the appropriate equation:

-   Inverting: (A_v = V\_{out}/V\_{in})
-   Non-inverting: (A_v = V\_{out}/V\_{in})
-   Differential: (A_d = V\_{out}/(V_2-V_1))

For the inverting amplifier, retain the negative sign to indicate phase
inversion.

## 8. Comparison of Simulation and Hardware

Discuss the following after testing:

-   Whether the measured gain agrees with the theoretical gain.
-   Whether the inverting output is 180° out of phase.
-   Whether the non-inverting output is in phase.
-   Whether the differential output follows the difference between the
    two inputs.
-   Possible reasons for differences: resistor tolerance, op-amp input
    offset voltage, input bias current, loading, supply variation,
    breadboard wiring and measurement error.

Do not enter assumed hardware readings. Record actual measured values.

## 9. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             Possible check
  ----------------------------------- -----------------------------------
  No output                           Check IC orientation, supply rails,
                                      ground and output pin

  Output stuck near a rail            Check feedback wiring, input level
                                      and supply connections

  Output is distorted                 Reduce input amplitude or
                                      frequency; check output swing

  Gain is incorrect                   Verify resistor values and feedback
                                      connections

  Differential output is inaccurate   Check that the two resistor ratios
                                      match

  LTspice gives a convergence/model   Verify the op-amp model, power pins
  error                               and simulation settings
  -----------------------------------------------------------------------

## 10. Safety Precautions

-   Switch off the supply before modifying the breadboard.
-   Verify the polarity and voltage of the dual supply before connecting
    the IC.
-   Never exceed the op-amp's datasheet ratings.
-   Use a common ground for the signal generator, circuit and
    oscilloscope.
-   Begin with a low input amplitude to avoid output saturation.
-   Avoid shorting the output to ground or either supply rail.

## 11. Conclusion

The inverting, non-inverting and differential amplifiers are designed
and studied using LTspice simulation and hardware implementation. Their
gains are determined using the standard op-amp equations, and their
outputs are compared with practical measurements. The experiments
demonstrate phase inversion in the inverting amplifier, in-phase
amplification in the non-inverting amplifier, and difference
amplification in the differential amplifier.

------------------------------------------------------------------------

## 12. Project File Checklist

Include the following items in the project submission:

-   [ ] LTspice schematic for the inverting amplifier
-   [ ] LTspice transient output plot for the inverting amplifier
-   [ ] LTspice schematic for the non-inverting amplifier
-   [ ] LTspice transient output plot for the non-inverting amplifier
-   [ ] LTspice schematic for the differential amplifier
-   [ ] LTspice output plot for the differential amplifier
-   [ ] Photograph of each completed hardware circuit
-   [ ] Oscilloscope or multimeter readings
-   [ ] Completed observation and comparison table
-   [ ] Final conclusion

**Suggested folder structure**

``` text
OpAmp_Amplifier_Project/
├── README.md
├── LTspice/
│   ├── Inverting/
│   ├── Non_Inverting/
│   └── Differential/
├── Hardware_Photos/
└── Results/
```
