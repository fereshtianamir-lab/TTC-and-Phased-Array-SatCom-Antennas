# TT&C and Phased-Array SatCom Antennas

Ka-band circularly polarized phased-array antennas for satellite communications, simulated in ANSYS HFSS (2021).

<p align="center"><img src="Ka-Band-CP-Array-16x16/array_16x16_hfss_model.jpg" width="420" alt="16x16 Ka-band phased array, HFSS model"></p>

## Models

| Model | Elements | Aperture | Frequency | Highlights |
|---|---|---|---|---|
| [Ka-band CP phased array 16×16](Ka-Band-CP-Array-16x16/) | 256 | ≈ 175 × 175 mm | 16–21 GHz (Ka downlink) | Beam steering, ≈ 31.5 dB peak gain at broadside |
| [Ka-band CP phased array 8×8](Ka-Band-CP-Array-8x8/) | 64 | ≈ 88 × 88 mm | 16–21 GHz (Ka downlink) | Compact tile, checked at wide scan (θ = 60°) |

Both arrays use the same element: a probe-fed stacked patch with two truncated corners for circular polarization, on a Rogers RO4003 / foam / RO4003 stack-up (≈ 1.6 mm) with an 11 × 11 mm unit cell (≈ 0.68 λ at 18.5 GHz). Progressive-phase excitation steers the beam electronically. Target use: Ka-band satcom user terminals (satcom-on-the-move, LEO/GEO), receive at about 17.7–21.2 GHz.

## Download and simulate

Each model folder includes the original ANSYS Electronics Desktop project (`.aedt`). Open the file on GitHub and click **Download raw file**, or use **Code → Download ZIP** to get everything. The geometry uses the ACIS kernel, so AEDT 2025 R1 and later cannot open it directly: open and save it once in AEDT 2024 R2 (or earlier) to convert it to Parasolid. Results are not included; re-run the analysis to regenerate them.

## Related

More antenna and RF models (SIW, horn, helix, spiral, LPDA and transmission lines): [RF-Antenna](https://github.com/fereshtianamir-lab/RF-Antenna).
