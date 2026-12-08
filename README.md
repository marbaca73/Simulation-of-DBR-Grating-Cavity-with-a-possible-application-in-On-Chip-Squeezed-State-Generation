# Simulation of the DBR Grating Cavity with a possible application in On-Chip Squeezed State Generation for Photonic Quantum Computing

**University of New Mexico — Department of Electrical and Computer Engineering**  
**Center for High Technology Materials (CHTM), Albuquerque, NM**

**Authors:** Stuart Lee, Marisa Baca, Richard Posse, Angok Mangong  
**Advisors:** Dr. Marek Osinski, Yves Ngenzi

---

## Overview

This repository contains the simulation scripts, Jupyter notebooks, and RSoft CAD configuration files developed to model and optimize on-chip optical microcavities for **1550 nm** quantum squeezed-state light generation. The project progresses from 1D analytical/numerical modeling of planar Distributed Bragg Reflectors (DBRs) to 3D Finite-Difference Time-Domain (FDTD) simulations of Silicon-on-Insulator (SOI) Waveguide Bragg Gratings (WBGs) with localized defect cavities designed to couple with a quantum dot.

---

## Simulation Frameworks & Key Parameters

### 1. 1D Planar DBR Cavity (Python / Transfer Matrix Method)
* **Structure:** Alternating quarter-wave $\text{Si}$ / $\text{SiO}_2$ mirror pairs surrounding a $\text{Si}$ cavity targeted at $\lambda_0 = 1550\text{ nm}$.
* **Analysis Performed:**
  * Internal electric field intensity ($|E|^2$) profiles.
  * Oblique incidence and polarization dependence ($s$- and $p$-polarization from $0^\circ$ to $45^\circ$).
  * Quality factor ($Q = \lambda_{\text{res}} / \text{FWHM}$) vs. cavity thickness, wavelength, and mirror pair count.
  * 1D effective mode volume ($V_{\text{eff}}$) and lossless energy conservation verification ($R + T = 1$).

### 2. 3D Waveguide Bragg Grating (Tidy3D FDTD)
* **Framework:** Adapted from Flexcompute's Tidy3D Waveguide Bragg Gratings notebook.
* **Materials:** Lossless Silicon ($n = 3.47$, $\varepsilon_r = 3.47^2$) core/gratings on a $\text{SiO}_2$ ($n = 1.44$, $\varepsilon_r = 1.44^2$) substrate with air cladding ($n = 1.0$).
* **Geometry:**
  * Waveguide core: $0.45~\mu\text{m}$ width $\times$ $0.22~\mu\text{m}$ height
  * Corrugation width: $0.05~\mu\text{m}$ per side (50% duty cycle)
  * Grating period ($\Lambda$): $0.324\text{--}0.331~\mu\text{m}$
  * Defect length ($L_d$): $0.467~\mu\text{m}$ (and $2\Lambda$ test sweeps)
* **Outputs:** Broadband transmission and reflection spectra ($R + T \approx 1$) centered at $1550\text{ nm}$, plus spatial field intensity ($|E_y|^2$) maps for prospective quantum dot placement.

### 3. 3D Waveguide Bragg Grating (Synopsys RSoft CAD / FullWAVE)
* **Single-Cavity Design:** 100 grating periods ($\Lambda = 0.324~\mu\text{m}$), defect length $L_d = 0.486~\mu\text{m}$, $\text{Si}$ core/gratings, and $\text{SiO}_2$ substrate/center defect with a near-field monitor.
* **Dual-Cavity Design:** 90 periods total (three 30-period grating sections, $\Lambda = 0.324~\mu\text{m}$) with two $0.558~\mu\text{m}$ defect cavities positioned at $z = -16.5~\mu\text{m}$ and $z = 16.3~\mu\text{m}$, evaluated using time and spectral field monitors (`Mon#603`, `Mon#604`, `Mon#605`).

---

## Getting Started

### Prerequisites
* **Python 3.9+** with `numpy`, `scipy`, and `matplotlib`
* **Tidy3D** (for 3D FDTD notebooks) and a Flexcompute API key
* **Synopsys RSoft CAD / FullWAVE** (to open and run the `.ind` simulation files)

### Installation
```bash
git clone https://github.com/marbaca73/Modeling-On-Chip-Quantum-Squeezed-State-Generation.git
cd Modeling-On-Chip-Quantum-Squeezed-State-Generation
pip install numpy scipy matplotlib tidy3d
```

To run the Tidy3D notebooks, configure your API key in Python before executing the simulation cells:
```python
import tidy3d.web as web
web.configure("YOUR_TIDY3D_API_KEY")
```

---

## Acknowledgments

* We gratefully acknowledge the **Department of Electrical and Computer Engineering at the University of New Mexico** and the **Center for High Technology Materials (CHTM)** for providing laboratory equipment, software access, and facilities.
* We thank **Dr. Marek Osinski** and **Yves Ngenzi** for their guidance on modeling and experimental design.
* **AI Tool Disclosure:** In accordance with IEEE policy, the authors acknowledge the use of **Google Gemini** to assist with Python simulation script development, debugging, LaTeX formatting, and summarizing relevant technical literature. All simulation results, analyses, and code were independently verified and approved by the authors.

## References
* Flexcompute, *"Waveguide Bragg Gratings,"* Tidy3D Documentation.
* Flexcompute, *"Distributed Bragg Reflector Cavity,"* Tidy3D Documentation.
* L. Nevou, *Light_WaveTransmission1D*, GitHub Repository.
* Z. Tahir *et al.*, *"Highly reflective distributed Bragg reflectors for planar microcavities: From modelling to experimentation,"* Trans. Electr. Electron. Mater., 2023.
* C. Koks and M. P. van Exter, *"Microcavity resonance condition, quality factor, and mode volume are determined by different penetration depths,"* Opt. Express, vol. 29, no. 5, pp. 6879–6889, 2021.
