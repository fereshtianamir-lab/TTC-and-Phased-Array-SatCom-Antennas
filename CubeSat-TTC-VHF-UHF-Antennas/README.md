# CubeSat TT&C Antennas, VHF/UHF (HFSS)

[← Back to overview](../README.md)

> **Satellite communications:** deployable tape-blade antennas for the telemetry, tracking and command (TT&C) link of a 6U CubeSat.

![VHF and UHF turnstiles on a 6U CubeSat with simulated radiation patterns, S11 and axial ratio](overview.png)

*Optimized VHF and UHF turnstiles deployed around a 6U CubeSat, with their simulated radiation patterns, return loss and axial ratio.*

## What TT&C antennas do

TT&C (telemetry, tracking and command) is the link a satellite uses to stay in contact with its ground station. Telemetry goes down: battery, temperature, attitude and payload status. Commands go up: mode changes, software updates and payload scheduling. Ranging and Doppler measurements on the same link let the ground track the orbit. The link has to work in any attitude: right after deployment, while the satellite is still tumbling, or in safe mode. TT&C antennas are therefore low-gain, nearly omnidirectional antennas, and on small satellites they usually work at VHF and UHF. Circular polarization, as in the turnstile layout here, removes the polarization-mismatch and Faraday-rotation losses of a linear link through the ionosphere.

**Application:** TT&C antennas for a 6U CubeSat, covering the VHF (137–138 MHz) and UHF (400–402 MHz) bands. Three antenna layouts were simulated in ANSYS HFSS with the full CubeSat body included: single monopoles, monopole pairs (linear polarization) and VHF + UHF turnstiles (circular polarization).

## Common specifications

| Parameter | Value |
|---|---|
| Platform | 6U CubeSat, 100 × 226 × 366 mm, aluminium body |
| Antennas | Tape-blade monopoles, 4 mm wide, 0.1 mm thick, Nitinol |
| VHF band | 137–138 MHz |
| UHF band | 400–402 MHz |
| Matching | S11 < −10 dB in both bands for every layout |
| Solver | ANSYS HFSS (antennas and CubeSat body together) |

## Layouts and results

| Layout | Polarization | Monopole length (VHF / UHF) | VHF result | UHF result |
|---|---|---|---|---|
| 1. One VHF + one UHF monopole | Linear | 54 cm / 17.1 cm | Gain 2.0 dBi (realized 1.9 dBi); gain above −3.8 dB over ≈ 248° (68 % of the pattern) | Gain 4.6 dBi (realized 4.2 dBi); 5.1 dBi with all ports active |
| 2. Two VHF + two UHF monopoles, 180° phase | Linear | 54 cm / 17.1 cm | Gain 2.2 dBi (realized 1.4 dBi), maximum along z; gain above −3.8 dB over ≈ 208° | Gain 5.3 dBi (realized 4.5 dBi); gain above −13.3 dB in every direction |
| 3a. VHF + UHF turnstiles, 90° phase steps | Circular | 51.8 cm / 16 cm | Gain 2.7 to −3.8 dBi, maximum along +z; axial ratio > 4 dB at θ = 0° | Gain above −12.3 dB; axial ratio ≈ 2.2 dB at θ = 0° |
| 3b. Optimized turnstiles, 80° (VHF) and 100° (UHF) phase steps | Circular | 51.8 cm / 16 cm | Gain 2.66 to −4.42 dBi; over 95 % of the pattern above −3.8 dB; axial ratio 2.47 dB at θ = 0° | Gain above −11.5 dB; axial ratio ≈ 2.2 dB at θ = 0° |

In the optimized turnstile layout the VHF monopoles sit 2 cm and the UHF monopoles 3 cm from the CubeSat edges, and every blade starts 0.5 cm from the edge. The VHF turnstile has a higher-order mode near 400 MHz. That mode couples into the UHF band and, together with the shadowing of the long VHF blades, makes the UHF pattern asymmetric.

## Figures

### Layouts

| Optimized turnstiles | Initial turnstiles |
|---|---|
| ![Optimized turnstiles](turnstile_optimized_geometry.png) | ![Initial turnstiles](turnstile_initial_geometry.png) |
| **Two monopoles per band** | **One monopole per band** |
| ![Two monopoles per band](two_monopoles_geometry.png) | ![One monopole per band](single_monopoles_geometry.png) |

### Radiation patterns on the CubeSat

| VHF turnstile | UHF turnstile | VHF monopole pair |
|---|---|---|
| ![VHF turnstile pattern](vhf_turnstile_pattern_on_cubesat.png) | ![UHF turnstile pattern](uhf_turnstile_pattern_on_cubesat.png) | ![VHF monopole pair pattern](vhf_two_monopoles_pattern_on_cubesat.png) |

### Optimized turnstiles: S11, gain and axial ratio

| VHF | UHF |
|---|---|
| ![S11, VHF turnstile](s11_vhf_turnstile_optimized.png) | ![S11, UHF turnstile](s11_uhf_turnstile_optimized.png) |
| ![3-D gain, VHF turnstile](gain_3d_vhf_turnstile_optimized.png) | ![3-D gain, UHF turnstile](gain_3d_uhf_turnstile_optimized.png) |
| ![Axial ratio, VHF turnstile](axial_ratio_vhf_turnstile_optimized.png) | ![Axial ratio, UHF turnstile](axial_ratio_uhf_turnstile_optimized.png) |

## Conclusion

Layout 2 suits a linearly polarized link: both bands peak along z. If only one VHF or one UHF blade deploys, the system falls back to layout 1 and still closes the link. Layout 3 (turnstiles with tuned phase steps) gives circular polarization in both bands, with the maximum along z.

Source files are not included for this model; the figures come from the original HFSS simulation report.
