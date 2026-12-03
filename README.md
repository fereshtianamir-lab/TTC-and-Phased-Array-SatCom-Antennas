# TT&C and Phased-Array SatCom Antennas

Satellite-communication antennas simulated in ANSYS HFSS: Ka-band circularly polarized phased arrays for satcom user terminals, and VHF/UHF TT&C (telemetry, tracking and command) antennas for a 6U CubeSat.

<p align="center"><img src="Ka-Band-CP-Array-16x16/array_16x16_hfss_model.jpg" width="420" alt="16x16 Ka-band phased array, HFSS model"></p>

## Models

| Model | Elements | Aperture | Frequency | Highlights |
|---|---|---|---|---|
| [Ka-band CP phased array 16×16](Ka-Band-CP-Array-16x16/) | 256 | ≈ 175 × 175 mm | 16–21 GHz (Ka downlink) | Beam steering, ≈ 31.5 dB peak gain at broadside |
| [Ka-band CP phased array 8×8](Ka-Band-CP-Array-8x8/) | 64 | ≈ 88 × 88 mm | 16–21 GHz (Ka downlink) | Compact tile, checked at wide scan (θ = 60°) |
| [CubeSat TT&C antennas, VHF/UHF](CubeSat-TTC-VHF-UHF-Antennas/) | 2–8 tape-blade monopoles (monopole pairs or turnstiles) | 6U CubeSat, 100 × 226 × 366 mm | 137–138 MHz and 400–402 MHz | Linear or circular polarization; optimized turnstiles with ≈ 2.5 dB axial ratio at zenith |

Both arrays use the same element: a probe-fed stacked patch with two truncated corners for circular polarization, on a Rogers RO4003 / foam / RO4003 stack-up (≈ 1.6 mm) with an 11 × 11 mm unit cell (≈ 0.68 λ at 18.5 GHz). Progressive-phase excitation steers the beam electronically. Target use: Ka-band satcom user terminals (satcom-on-the-move, LEO/GEO), receive at about 17.7–21.2 GHz.

## Gallery

### Ka-band CP phased arrays

<table>
<tr>
<td align="center" width="33%"><a href="Ka-Band-CP-Array-16x16/array_16x16_hfss_model.jpg"><img src="Ka-Band-CP-Array-16x16/array_16x16_hfss_model.jpg" width="260" alt="16×16 array, HFSS model"></a><br><sub>16×16 array, HFSS model</sub></td>
<td align="center" width="33%"><a href="Ka-Band-CP-Array-16x16/beam_steering_gain_patterns.jpg"><img src="Ka-Band-CP-Array-16x16/beam_steering_gain_patterns.jpg" width="260" alt="16×16 array, beam-steering gain patterns"></a><br><sub>16×16 array, beam-steering gain patterns</sub></td>
<td align="center" width="33%"><a href="Ka-Band-CP-Array-16x16/element_stackup_3d.png"><img src="Ka-Band-CP-Array-16x16/element_stackup_3d.png" width="260" alt="Stacked-patch element, 3D stack-up"></a><br><sub>Stacked-patch element, 3D stack-up</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="Ka-Band-CP-Array-8x8/array_8x8_top_view.png"><img src="Ka-Band-CP-Array-8x8/array_8x8_top_view.png" width="260" alt="8×8 array, top view"></a><br><sub>8×8 array, top view</sub></td>
<td align="center" width="33%"><a href="Ka-Band-CP-Array-8x8/element_layout_stackup.png"><img src="Ka-Band-CP-Array-8x8/element_layout_stackup.png" width="260" alt="8×8 element layout and stack-up"></a><br><sub>8×8 element layout and stack-up</sub></td>
<td></td>
</tr>
</table>

### CubeSat TT&C antennas (VHF/UHF)

<table>
<tr>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/overview.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/overview.png" width="260" alt="TT&C antennas on the 6U CubeSat"></a><br><sub>TT&C antennas on the 6U CubeSat</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/single_monopoles_geometry.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/single_monopoles_geometry.png" width="260" alt="Single monopoles, geometry"></a><br><sub>Single monopoles, geometry</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/two_monopoles_geometry.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/two_monopoles_geometry.png" width="260" alt="Monopole pair, geometry"></a><br><sub>Monopole pair, geometry</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/turnstile_initial_geometry.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/turnstile_initial_geometry.png" width="260" alt="Turnstile, initial geometry"></a><br><sub>Turnstile, initial geometry</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/turnstile_optimized_geometry.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/turnstile_optimized_geometry.png" width="260" alt="Turnstile, optimized geometry"></a><br><sub>Turnstile, optimized geometry</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/vhf_two_monopoles_pattern_on_cubesat.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/vhf_two_monopoles_pattern_on_cubesat.png" width="260" alt="VHF monopole pair, pattern on CubeSat"></a><br><sub>VHF monopole pair, pattern on CubeSat</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/vhf_turnstile_pattern_on_cubesat.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/vhf_turnstile_pattern_on_cubesat.png" width="260" alt="VHF turnstile, pattern on CubeSat"></a><br><sub>VHF turnstile, pattern on CubeSat</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/uhf_turnstile_pattern_on_cubesat.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/uhf_turnstile_pattern_on_cubesat.png" width="260" alt="UHF turnstile, pattern on CubeSat"></a><br><sub>UHF turnstile, pattern on CubeSat</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/gain_3d_vhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/gain_3d_vhf_turnstile_optimized.png" width="260" alt="Optimized VHF turnstile, 3D gain"></a><br><sub>Optimized VHF turnstile, 3D gain</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/gain_3d_uhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/gain_3d_uhf_turnstile_optimized.png" width="260" alt="Optimized UHF turnstile, 3D gain"></a><br><sub>Optimized UHF turnstile, 3D gain</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/axial_ratio_vhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/axial_ratio_vhf_turnstile_optimized.png" width="260" alt="Optimized VHF turnstile, axial ratio"></a><br><sub>Optimized VHF turnstile, axial ratio</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/axial_ratio_uhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/axial_ratio_uhf_turnstile_optimized.png" width="260" alt="Optimized UHF turnstile, axial ratio"></a><br><sub>Optimized UHF turnstile, axial ratio</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/s11_vhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/s11_vhf_turnstile_optimized.png" width="260" alt="Optimized VHF turnstile, S11"></a><br><sub>Optimized VHF turnstile, S11</sub></td>
<td align="center" width="33%"><a href="CubeSat-TTC-VHF-UHF-Antennas/s11_uhf_turnstile_optimized.png"><img src="CubeSat-TTC-VHF-UHF-Antennas/s11_uhf_turnstile_optimized.png" width="260" alt="Optimized UHF turnstile, S11"></a><br><sub>Optimized UHF turnstile, S11</sub></td>
<td></td>
</tr>
</table>

## Download and simulate

Each phased-array folder includes the original ANSYS Electronics Desktop project (`.aedt`); the CubeSat TT&C folder has figures and results only. Open the file on GitHub and click **Download raw file**, or use **Code → Download ZIP** to get everything. The geometry uses the ACIS kernel, so AEDT 2025 R1 and later cannot open it directly: open and save it once in AEDT 2024 R2 (or earlier) to convert it to Parasolid. Results are not included; re-run the analysis to regenerate them.

## Related

More antenna and RF models (SIW, horn, helix, spiral, LPDA and transmission lines): [RF-Antenna](https://github.com/fereshtianamir-lab/RF-Antenna).
