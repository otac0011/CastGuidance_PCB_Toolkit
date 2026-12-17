# CastGuidance PCB Toolkit

**Documentation hub:** <https://otac0011.github.io/CastGuidance_PCB_Toolkit/> — download links, user manual, verification details, datasheets.

**Validation scoreboard:** <https://otac0011.github.io/CastGuidance_PCB_Toolkit/validation.html> — every tool against exact results, published papers and standards, solver results and measured data, with the known failures stated.

> **Releases-only repository.** This repo hosts the prebuilt Windows installer / executable for CastGuidance PCB Toolkit. The source code is proprietary and lives in a private repository.

## Get the latest release

→ **[Download the latest release](https://github.com/otac0011/CastGuidance_PCB_Toolkit/releases/latest)** (Windows installer, ~320 MB, includes the openEMS 3D engine)

Run `CastGuidancePCBToolkit-Setup-<version>.exe`. On first launch you'll be asked to accept the End User License Agreement. The app is self-contained — no separate .NET install is needed. A browser version (everything except the 3D openEMS solver and the local AI helper) runs at <https://otac0011.github.io/CastGuidance_PCB_Toolkit/app/>.

## What it does

A desktop tool for PCB engineering, around 50 calculators and wizards across:

- **Core PCB** — trace impedance from a built-in 2D field solver (validated to 0.2 % against exact results) plus Hammerstad-Jensen / Cohn closed forms and 3D FDTD Z₀ via openEMS, a laminate builder (glass style, resin content, 29 laminate families), current carrying (IPC-2152 + IPC-2221), fusing current, via R/L/C and stub analysis
- **Signal Integrity** — channel insertion-loss budget, jitter budget, conductor + dielectric loss with surface-roughness models, **Via Stub Impact analyzer** with 20 SerDes protocol presets and 3D sensitivity surface
- **RF / Microwave** — Pi-pad / T-pad attenuators, L / Pi / T lumped LC matching with parasitic-aware S11, multi-section λ/4 transformers (binomial + Chebyshev), Smith chart matching. Each has a **3D sensitivity-surface tolerance analysis**.
- **Power Integrity** — PDN target impedance, MLCC DC-bias derating, decap-bank Z(f) analyzer, mounting inductance
- **High-Speed Digital** — DDR length matching
- **EMC**, **Thermal**, **Mechanical / DFM**, **Filters**, **Power Electronics**, **Reference**
- A **PCB Design Wizard** that works out the stackup, laminate, vias and trace widths from your BGA, interfaces and power rails, shows three boards one step apart and gives a design plan for the one you pick (GND planes only — power routed as wide traces), and a **Bulk Capacitance Wizard** that shows where in each datasheet to find the numbers that size a rail's capacitance

## License

Distributed under a **proprietary End User License Agreement** — see [`LICENSE`](LICENSE).

**Summary** (the file is authoritative):

- ✅ Install and use on any device you own — personal, educational, or commercial
- ✅ Share **unmodified** copies (no fee)
- ❌ Sell, sublicense, or rent
- ❌ Modify, reverse-engineer, or create derivative works
- ❌ Distribute in modified form
- ❌ Remove or obscure copyright notices

This is **not** open-source software. Source code is held privately.

## Datasheets

The "Open Datasheet" button inside the toolkit links to PDFs hosted on this repository's GitHub Pages:

→ <https://otac0011.github.io/CastGuidance_PCB_Toolkit/>

## Reporting a bug

[Open an issue](https://github.com/otac0011/CastGuidance_PCB_Toolkit/issues). Please include the toolkit version (visible in the title bar), what page or wizard step you were on, and a screenshot if applicable.

## Disclaimer

PCB designs and electronic circuits can pose safety and reliability risks. All values, recommendations, and outputs produced by this toolkit are **starting points for engineering judgment only** — not a substitute for qualified engineering review against the applicable safety standards, regulatory requirements, electrical codes, and performance specifications for your specific design.

---

© 2026 CastGuidance PCB Toolkit Developer. All rights reserved.