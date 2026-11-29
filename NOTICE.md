# Notices, licences and attribution

## 1. Original contributions of this project — Apache-2.0
Copyright 2026 Pantelis Fraidakis and Iason Dimopoulos, DUTh-FET Lab, Democritus University of Thrace (DUTh).
Licensed under the Apache License 2.0 (see [`LICENSE`](LICENSE)).

This covers:
- the physical design in `gds/` and `lef/`, except the logo cell (part 3);
- `docs/info.md`, `README.md` and `production.sha256`;
- the layout images in `images/` and `docs/`, except the logo itself (part 3).

## 2. Circuit design — DUTh IC Design Course
- **Source.** The amplifier circuit (topology, device sizes, compensation) is the DUTh IC Design Course schematic `parameter_extraction/opamp_for_symbol.sch`, in https://github.com/Panteloukos/IC_Design_Course_DUTh, commit `995c706f531da82804771ebe006d9f40808a73f0`. Its author is Pantelis Fraidakis (GitHub `Panteloukos`).
- **Copyright.** The schematic files are not included in this repository. They are published, with the author's permission, in the research repository https://github.com/JasonDim/duth-sky130-opamp-tinytapeout. They are not relicensed under Apache-2.0.

## 3. DUTh-FET Lab artwork
The DUTh-FET Lab logo is in:
- `images/duth_fet_lab_logo.png`;
- the metal-4 cell `tt_um_duth_opamp_logo` inside `gds/tt_um_duth_opamp.gds`;
- the logo regions of the layout images.

Copyright DUTh-FET Lab, Democritus University of Thrace. It is published with the laboratory's authorization. It is a mark of the laboratory, and no licence to use it is granted.

## 4. Third-party material (Apache-2.0)
| Material | Origin |
|---|---|
| `.github/workflows/`, `info.yaml` structure, `src/project.v` template, `docs/info.md` template, `test/requirements.txt`, `LICENSE` text, `.gitignore` | Tiny Tapeout `ttsky-analog-template` (this repository was generated from it) |
| PDK device cells instantiated in the layout | SkyWater SKY130 PDK via open_pdks |
