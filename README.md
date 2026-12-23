# Buck converter in LTspice: 12 V to 5 V, 2 A

I designed and simulated a buck converter that steps 12 V down to 5 V at 2 A. I measured its efficiency, losses and ripple, then added a feedback loop so that it holds 5 V by itself when the load changes.

**Main results (simulation)**

- 94.3% efficiency at full load (2 A)
- Output held at 5.00 V at both full load and light load
- Output stays within about 1.4% of 5 V when the load jumps between 1 A and 2 A

## Specification

| Quantity | Value |
|---|---|
| Input voltage | 12 V |
| Output voltage | 5 V |
| Full load current | 2 A (2.5 Ω) |
| Switching frequency | 200 kHz |
| Inductor | 22 µH, 30 mΩ series resistance |
| Output capacitor | 100 µF, 20 mΩ ESR |
| MOSFET / diode | BSC120N03MS / MBRS340 |

## Design

- Ideal duty cycle: D = Vout / Vin = 5 / 12 = 0.417
- Inductor ripple current: ΔI = (Vin − Vout) × D / (f × L)

In simulation, the ideal duty cycle gave only about 4.8 V because of the voltage lost in the diode and other parts. I raised it to 0.435 for the open-loop tests.

| Inductor ripple current | Calculated (D = 0.435) | Simulated |
|---|---|---|
| 100 kHz | 1.38 A | 1.39 A |
| 200 kHz | 0.69 A | 0.70 A |
| 400 kHz | 0.35 A | 0.36 A |

## Open-loop results

| Load | Output voltage | Efficiency |
|---|---|---|
| 2.5 Ω | 4.97 V | 94.3% |
| 5 Ω | 5.04 V | 95.4% |
| 10 Ω | 5.09 V | 95.9% |
| 25 Ω | **6.23 V** | 96.9% |

![Efficiency against load current](efficiency_vs_load.png)

**Where the power is lost at full load (0.60 W in total)**

| Part | Loss | Share |
|---|---|---|
| Diode | 0.45 W | 75% |
| Inductor resistance | 0.12 W | 20% |
| MOSFET and the rest | 0.03 W | 5% |

## Adding feedback

At light load (25 Ω), the converter entered discontinuous conduction and the open-loop output rose to 6.23 V. I added a feedback loop that measures the output and shortens the on-time automatically, which brought it back to 5.00 V.

The loop works like this:

1. Two 10 kΩ resistors halve the output voltage.
2. An error amplifier compares that with a 2.5 V reference.
3. A comparator checks the error signal against a 200 kHz ramp and sets the MOSFET's on-time.

A type III compensator keeps the loop stable, and the reference rises over 2 ms (soft start) to limit the inrush current.

![Closed-loop schematic](day4_closed_loop_schematic.png)

| Load | Open loop | Closed loop |
|---|---|---|
| 2.5 Ω | 4.97 V | 5.00 V |
| 25 Ω | 6.23 V | 5.00 V |

### Soft start and load step

The load rises from 1 A to 2 A at 5 ms and falls back to 1 A at 6 ms.

![Output voltage from 0 to 7 ms](day4_soft_start_and_load_step.png)

![Output voltage during the load step](day4_load_step_plot.png)

| Load change | Output |
|---|---|
| 1 A to 2 A | dips by about 63 mV (1.3%) |
| 2 A to 1 A | rises by about 70 mV (1.4%) |

## What I learned

- The diode wastes most of the power, about 75% of the total loss at full load.
- A higher switching frequency reduces the ripple but increases the switching loss, because the MOSFET loses a little energy every time it switches. The MOSFET and other losses rose from 0.030 W at 200 kHz to 0.045 W at 400 kHz.
- A fixed duty cycle is not enough. When the load becomes light, the output rises unless a feedback loop corrects it.

## Limits and next steps

- This is a simulation only. I have not built the hardware.
- The error amplifier, comparator and gate drive are ideal models, and the efficiency does not include the gate-drive power.
- Next step: replace the diode with a second MOSFET (synchronous rectification) to reduce the biggest loss.

## Files

- `buck_open_loop.asc`: open-loop circuit
- `buck_close_loop.asc`: closed-loop circuit with the load step

Open them in [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) and press Run.

*Sarah Nkansah, BSc Electrical Engineering, KNUST*
