# Thilo Yoo (유병철)

Chemical engineering undergraduate at Soongsil University, Seoul.
Design of experiments and response-surface analysis, transport and interfacial
calculations, and the tools I write to do that work.

숭실대학교 화학공학과 학부생. 실험계획법과 반응표면 분석, 전달현상·계면 계산,
그리고 그 작업에 쓰는 도구를 직접 만듭니다.

3rd year, 4th from March 2027. Everything here is coursework, a competition entry
or a tool I built for myself. None of it is peer-reviewed or lab-validated. Each
repository states its own limits — read those before citing anything.

## What I work on

**Formulation DoE.** Response-surface analysis (Box–Behnken, CCD) of a
high-concentration monoclonal antibody formulation over pH, ionic strength and
Polysorbate 80, with the results read against aggregation mechanisms
(Lumry–Eyring, DLVO, interfacial adsorption). The responses are in-silico and
calibrated from literature, not measured in a lab. The figures in `sciforge` use
synthetic data and exist to test the code.

**Protein structure triage** *(archived 2026-07, direction set aside 2026-09).*
Missense variant analysis for iduronate-2-sulfatase (IDS, PDB `5FQL`), separating
buried structural positions from surface patches that could be targeted instead.
Kept as a record of the reasoning. No residual-activity assay was ever run.

**Interfaces and heat.** Omniphobic lenticular surfaces — breakthrough pressure,
the Cassie–Baxter entry condition, Furmidge shedding — and thermal control for
data centres and transmission lines. The lenticular panel was built and measured
in 2026-12: commercial flat-surface coating failed, with oil wetting the grooves
between lenses (n = 1). The nanosphere texture the calculation supports has not
been fabricated.

## Repositories

### [sciforge](https://github.com/thilo-yoo/sciforge)
DoE and response-surface analysis, publication-size figures, and filling Korean
HWP forms without Hancom Office.

| | |
|:--|:--|
| **Needs** | Python 3.11+ · NumPy · SciPy · Pandas · Matplotlib. `olefile` for `.hwp`, `typst` for PDF output. |
| **Does** | Box–Behnken and CCD generation · second-order OLS with PRESS / predicted R² · pure-error and lack-of-fit ANOVA · constrained optimum search · 600-DPI raster and vector figures · layout-preserving HWP v5.0 and HWPX form filling |
| **Example data** | The `%HMW` figures are generated inside the CLI from a seeded quadratic plus noise, to check the pipeline. Not an experiment — see [`DATA_PROVENANCE.md`](https://github.com/thilo-yoo/sciforge/blob/main/examples/mab_qbd_demo/DATA_PROVENANCE.md). |

| Effect significance (LogWorth) | Design space contour (pH × NaCl) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/thilo-yoo/sciforge/main/docs/assets/fig1_pareto_logworth.png" width="410"/> | <img src="https://raw.githubusercontent.com/thilo-yoo/sciforge/main/docs/assets/fig3_qbd_contour_design_space.png" width="410"/> |

### [idsx-lab](https://github.com/thilo-yoo/idsx-lab)
Structure-based triage of IDS missense variants, written up as a site.

| | |
|:--|:--|
| **Site** | [thilo-yoo.github.io/idsx-lab](https://thilo-yoo.github.io/idsx-lab/) |
| **Target** | Human IDS · UniProt `P22304` · PDB `5FQL` |
| **Status** | Archived. Content frozen 2026-07-17, direction set aside 2026-09-23. Structures are AlphaFold Server predictions and are non-commercial use only. |

### [anjeondong-safety](https://github.com/thilo-yoo/anjeondong-safety)
Lenticular signage and a multisensory street-safety kit for redevelopment streets
in Dongjak-gu, Seoul.

| | |
|:--|:--|
| **Contains** | 40-LPI PETG lenticular signage, angle-triggered warnings, a map-layer concept |
| **Status** | Student policy-league proposal from 2026-07, not a deployed product. The coating it assumed was tested in 2026-12 and the off-the-shelf route failed; the README records what was measured. |

## Tools I use

Python (NumPy, SciPy, Pandas, Matplotlib), JMP Pro for DoE and RSM, MATLAB.
ChimeraX, PyMOL, AlphaFold Server, UniProt and PDB.
Typst and LaTeX for documents; `olefile`/`zlib` for HWP binaries.
