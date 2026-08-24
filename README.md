# Organization-as-CAS Characterization

Working title: **Organization-as-CAS Characterization of the Organizational Health Assessment**

This is a standalone LaTeX/Git project for the Organization-as-CAS characterization paper contribution (paper 5, Rung 3 of the calibration ladder) identified in the practicum proposal presentation.

## Status

- `main.tex` — **draft v0.1 (methods-forward), 2026-06-11**: full prose for
  Introduction, Background, The OHA and the OHRA, Architecture, and
  Characterization Design; Results are pre-registered shells pending
  FORWARD_PLAN Phase 8 (Rung-3 runs after the Rung-2 freeze). The OHRA is
  specified but not yet constructed (gap G1). `[LEAD]` flags = unverified
  literature; `[PENDING]` flags = later-phase outputs. Neither may survive
  into a submitted version. Characterization ≠ validation throughout
  (CON-008/CON-009 discipline).
- `MISSING_INFO_PLAN.md` — gap register (G1–G12) tying every missing input to
  its `oha-simulation-v2/docs/FORWARD_PLAN.md` phase, with start-now actions
  (OHRA construction, citation org-set, Phase-8 control-suite and
  pre-registration amendments).

## Build

```powershell
latexmk -pdf main.tex
```
