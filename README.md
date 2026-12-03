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

<table>
<tr>
<td align="center" width="50%"><a href="Ka-Band-CP-Array-16x16/"><img src="Ka-Band-CP-Array-16x16/array_16x16_hfss_model.jpg" width="380" alt="Ka-band CP phased array 16×16, HFSS model"></a><br><sub>Ka-band CP phased array (16×16), more images in <a href="Ka-Band-CP-Array-16x16/">the folder</a></sub></td>
<td align="center" width="50%"><a href="CubeSat-TTC-VHF-UHF-Antennas/"><img src="CubeSat-TTC-VHF-UHF-Antennas/overview.png" width="380" alt="CubeSat TT&C antennas, VHF/UHF"></a><br><sub>CubeSat TT&C antennas (VHF/UHF), more images in <a href="CubeSat-TTC-VHF-UHF-Antennas/">the folder</a></sub></td>
</tr>
</table>

## Download and simulate

Each phased-array folder includes the original ANSYS Electronics Desktop project (`.aedt`); the CubeSat TT&C folder has figures and results only. Open the file on GitHub and click **Download raw file**, or use **Code → Download ZIP** to get everything. The geometry uses the ACIS kernel, so AEDT 2025 R1 and later cannot open it directly: open and save it once in AEDT 2024 R2 (or earlier) to convert it to Parasolid. Results are not included; re-run the analysis to regenerate them.

## Related

More antenna and RF models (SIW, horn, helix, spiral, LPDA and transmission lines): [RF-Antenna](https://github.com/fereshtianamir-lab/RF-Antenna).
