# Thilo Yoo (Byeongcheol Yoo)

**Chemical & Bioprocess Engineering · Structural Biology · Scientific Computing & QbD Optimization**  
*숭실대학교 화학공학과 · 구조생물학 · 바이오공정 QbD 최적화 · 과학기술 수치모델링 및 문서 자동화*

**Undergraduate, 3rd year (4th year from March 2027).** Everything linked below is
coursework, a competition entry or a self-built tool. None of it is peer-reviewed
or lab-validated, and each repository states its own limits — please read those
before citing anything.

<p align="left">
  <a href="https://github.com/thilo-yoo/sciforge"><img src="https://img.shields.io/badge/Engine-SciForge_v0.2-0284C7?style=for-the-badge&logo=python&logoColor=white" alt="SciForge"/></a>
  <a href="https://thilo-yoo.github.io/idsx-lab/"><img src="https://img.shields.io/badge/Research_Portal-IDSX_Lab-2ea44f?style=for-the-badge" alt="IDSX Lab"/></a>
  <a href="https://github.com/thilo-yoo/anjeondong-safety"><img src="https://img.shields.io/badge/Civic_Tech-AnjeonDong_Safety-6B4C9A?style=for-the-badge" alt="AnjeonDong"/></a>
</p>

---

### 🧭 Engineering & Research Focus

I work at the intersection of **chemical-engineering transport/kinetic modeling**, **statistical Quality-by-Design (QbD)**, and **structural reasoning for therapeutic proteins**:

- **Bioprocess QbD & non-specific aggregation control**: response-surface (Box–Behnken / CCD) analysis of a high-concentration mAb formulation over `pH × ionic strength × Polysorbate 80`, read through mechanistic framing (Lumry–Eyring, DLVO, interfacial adsorption). The responses are **in-silico, literature-calibrated — not wet-lab measurements**; the figures in `sciforge` use synthetic data and are there to exercise the code.
- **Structural triage for lysosomal enzymes** *(archived 2026-07; direction set aside 2026-09)*: structure-first missense analysis for **iduronate-2-sulfatase (IDS, PDB `5FQL`)**, separating buried disease nodes from surface stabilization patches. Kept as a record of the reasoning; no residual-activity assay was ever run.
- **Interfacial & thermal systems**: omniphobic lenticular surfaces (breakthrough pressure, Cassie–Baxter entry condition, Furmidge shedding) and grid-interactive data-centre / transmission-line thermal control. The lenticular panel was built and measured in 2026-12: **commercial flat-surface coating failed** (oil wetted the lens grooves, n = 1); the nanosphere texture that the calculation supports has not been fabricated.

> 목표는 단순한 수치 적합이 아니라 **물리화학적 메커니즘과 통계적 설계 공간(Design Space)이 일치하는 재현 가능한 공학 시스템**을 구축하는 것입니다.

---

### 🚀 Featured Repositories & Live Portals

#### 1. [`thilo-yoo/sciforge`](https://github.com/thilo-yoo/sciforge) — Scientific QbD/DoE Optimization, 600-DPI Journal Figures & Korean HWP Engine

| | |
|:--|:--|
| **Repository** | [github.com/thilo-yoo/sciforge](https://github.com/thilo-yoo/sciforge) |
| **Core Stack** | Python 3.11+ · NumPy · SciPy · Pandas · Matplotlib (`ACS` / `Nature` 600-DPI) · `olefile`/`zlib` HWP v5.0 & HWPX · Typst |
| **Example data** | The `%HMW` figures below are produced from a **synthetic** response generated inside the CLI (seeded quadratic + noise), to verify the pipeline — not an experiment. See [`DATA_PROVENANCE.md`](https://github.com/thilo-yoo/sciforge/blob/main/examples/mab_qbd_demo/DATA_PROVENANCE.md). |
| **Capabilities** | • **DoE / RSM (`sciforge.doe`)**: Box–Behnken & CCD generation, 2nd-order OLS, Hat-matrix PRESS / $R^2_{\text{pred}}$, Lack-of-Fit ANOVA, LogWorth, L-BFGS-B Design Space solver<br>• **Publication Figures (`sciforge.fig`)**: 600-DPI raster & editable Type-42 vector PDF/SVG suite (Pareto, Parity/Residuals, 2D QbD Contour, 3D Surface)<br>• **Korean HWP Automation (`sciforge.hwp`)**: Layout-preserving binary OLE/DEFLATE & HWPX XML form injection |

| Effect Significance Pareto (`LogWorth`) | QbD Design Space Contour (`pH × NaCl`) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/thilo-yoo/sciforge/main/docs/assets/fig1_pareto_logworth.png" width="410"/> | <img src="https://raw.githubusercontent.com/thilo-yoo/sciforge/main/docs/assets/fig3_qbd_contour_design_space.png" width="410"/> |

---

#### 2. [`thilo-yoo/idsx-lab`](https://thilo-yoo.github.io/idsx-lab/) — Structure-Guided Decision Layer for IDS (Hunter Syndrome / MPS II)

| | |
|:--|:--|
| **Live Portal** | [thilo-yoo.github.io/idsx-lab](https://thilo-yoo.github.io/idsx-lab/) |
| **Repository** | [github.com/thilo-yoo/idsx-lab](https://github.com/thilo-yoo/idsx-lab) |
| **Master Package** | [Portal Page](https://thilo-yoo.github.io/idsx-lab/pages/master-package.html) · [Research Chronicle](https://github.com/thilo-yoo/idsx-lab/blob/main/docs/master-package/01_research_chronicle.md) · [ChemE Framework](https://github.com/thilo-yoo/idsx-lab/blob/main/docs/master-package/04_chemeng_framework.md) · [Advisor Deck (PPTX)](https://github.com/thilo-yoo/idsx-lab/blob/main/docs/master-package/IDSX_Master_Advisor_Presentation.pptx) |
| **Target** | Human IDS · UniProt `P22304` · PDB `5FQL` |
| **Status** | **Archived** — content frozen 2026-07-17, direction set aside 2026-09-23. Structures are AlphaFold Server (AlphaFold 3) predictions, non-commercial use only. |

---

#### 3. [`thilo-yoo/anjeondong-safety`](https://github.com/thilo-yoo/anjeondong-safety) — Omniphobic Lenticular & Multisensory Street Safety (Dongjak-gu)

| | |
|:--|:--|
| **Repository** | [github.com/thilo-yoo/anjeondong-safety](https://github.com/thilo-yoo/anjeondong-safety) |
| **Focus** | 40-LPI PETG lenticular safety signage · angle-triggered optical alerts · map-layer safety UX |
| **Status** | Student policy-league proposal (2026-07), **not a deployed product**. The omniphobic coating it assumed was tested in 2026-12 and the off-the-shelf route failed — the README records the measured outcome. |

---

### 🧰 Technical Stack

- **Scientific Modeling & Statistics**: Python (`NumPy`, `SciPy`, `Pandas`, `scikit-learn`), JMP Pro (DoE / RSM / Box–Behnken), MATLAB/Simulink
- **Structural & Biomolecular Analysis**: ChimeraX, PyMOL, AlphaFold Server, UniProt / ClinVar / PDB Pipelines
- **Scientific Publishing & Automation**: Typst, LaTeX, Keynote, Matplotlib (`SciencePlots` / ACS & Nature 600-DPI specs), Korean HWP v5.0 Binary (`olefile`/`zlib`) & HWPX Automation
