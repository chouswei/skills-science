---
name: analytical-chemistry-qa-qc
description: >-
  Use when framing recovery, spikes, precision, blanks, LOD/LOQ, or method
  comparison without inventing performance numbers (cross-cutting QA/QC).
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Analytical chemistry — QA/QC framing (cross-cutting)

Frame recovery, spikes, precision, blanks, LOD/LOQ, and independent-method comparison without fabricating performance numbers. Complements Skoog Part I and method validation practice.

## Steps

1. **Plan**: blank, duplicate, spike, CRM/SRM, or independent method (e.g. ICP vs colorimetry).
2. **Recovery / bias**: compute only with found vs reference values given.
3. **Precision**: repeatability vs reproducibility; %RSD only from data.
4. **LOD/LOQ**: state definition (e.g. 3σ/10σ) if requested; never invent σ.
5. **Control limits**: use user/SOP limits only.
6. **Report**: metric | value or TBD | source.

## Do not

- Invent recovery %, RSD, LOD, or pass bands.
- Declare a method “validated” from anecdotes.
