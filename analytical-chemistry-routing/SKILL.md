---
name: analytical-chemistry-routing
description: >-
  Use first for any analytical-chemistry ask — Skoog-aligned router to data
  quality, equilibria, gravimetry, titrimetry, electrochemistry, spectroscopy,
  MS, kinetics, separations, sample prep, lab ops, QA/QC.
metadata:
  pattern: pipeline
  version: "1.0.1"
---
# Analytical chemistry routing (Skoog-aligned) (v1.0.1)

Use first for any analytical-chemistry ask. Map to **one** primary skill. Curriculum anchor: Skoog, West, Holler, Crouch — *Fundamentals of Analytical Chemistry* 10e (Parts I–VII, ch. 1–37). Do not invent data, constants, or instrument specs.

## Part → skill

| Skoog part / chapters | Skill |
|----------------------|--------|
| Ch. 1 Nature of analytical chemistry | this routing + state the analytical problem |
| Part I ch. 2–5 Calculations, precision/accuracy, random error, statistics | [analytical-chemistry-data-quality](../analytical-chemistry-data-quality/SKILL.md) |
| Part I ch. 6 Sampling, standardization, calibration | [analytical-chemistry-calibration](../analytical-chemistry-calibration/SKILL.md) |
| Part II ch. 7–9 Aqueous equilibria, ionic strength, complex eq. systems | [analytical-chemistry-equilibria](../analytical-chemistry-equilibria/SKILL.md) |
| Part III ch. 10 Gravimetry | [analytical-chemistry-gravimetry](../analytical-chemistry-gravimetry/SKILL.md) |
| Part III ch. 11–15 + ch. 18 Titrimetry (acid–base, complexation, precip., redox titrations) | [analytical-chemistry-titrimetry](../analytical-chemistry-titrimetry/SKILL.md) |
| Part IV ch. 16–17, 19–21 Electrochem intro, potentials, potentiometry, electrolysis/coulometry, voltammetry | [analytical-chemistry-electrochemistry](../analytical-chemistry-electrochemistry/SKILL.md) |
| Part V ch. 22–26 Optical spectrochem, instruments, molecular Abs, fluorescence, atomic | [analytical-chemistry-spectroscopy](../analytical-chemistry-spectroscopy/SKILL.md) |
| Part V ch. 27 Mass spectrometry | [analytical-chemistry-mass-spectrometry](../analytical-chemistry-mass-spectrometry/SKILL.md) |
| Part VI ch. 28 Kinetic methods | [analytical-chemistry-kinetics](../analytical-chemistry-kinetics/SKILL.md) |
| Part VI ch. 29–32 Separations, GC, HPLC, other separations | [analytical-chemistry-separations](../analytical-chemistry-separations/SKILL.md) |
| Part VII ch. 33–35 Real samples, preparing samples, decompose/dissolve | [analytical-chemistry-sample-prep](../analytical-chemistry-sample-prep/SKILL.md) |
| Part VII ch. 36–37 Apparatus, unit ops, selected methods | [analytical-chemistry-lab-operations](../analytical-chemistry-lab-operations/SKILL.md) |
| Cross-cutting recovery / spikes / LOD framing / method compare | [analytical-chemistry-qa-qc](../analytical-chemistry-qa-qc/SKILL.md) |
| Lab hazards / PPE | [chemistry-lab-safety](../chemistry-lab-safety/SKILL.md) |
| Stoichiometry maths only | [chemistry-stoichiometry](../chemistry-stoichiometry/SKILL.md) |
| Assay working notes across turns or bots | a shared notes board (if your team has one) |
| KaTeX hygiene | [github-katex-math-hygiene](../github-katex-math-hygiene/SKILL.md) |

## Chapter checklist (coverage)

1 Nature · 2 Calculations · 3 Precision/accuracy · 4 Random errors · 5 Statistics · 6 Sampling/calibration · 7–9 Equilibria · 10 Gravimetry · 11–15 Titrimetry · 16–21 Electrochemistry (incl. redox titrations in titrimetry skill) · 22–26 Spectrochemical · 27 MS · 28 Kinetics · 29–32 Separations · 33–37 Practical/sample/lab ops.

## Defaults

- Never invent ε, K, E°, LOD, recoveries, or chromatogram numbers — mark TBD or use user/PDF values.
- Prefer SI / clear units; show formulas before plugging numbers.
- Illicit / weaponization: refuse actionable detail.
