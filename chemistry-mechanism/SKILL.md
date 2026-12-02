---
name: chemistry-mechanism
description: >-
  Use when explaining or reviewing reaction mechanisms, arrow-pushing,
  intermediates, or stereochemical paths.
metadata:
  pattern: pipeline
  version: "1.0.1"
---
# Chemistry mechanism

Explain or critique organic/inorganic reaction mechanisms without inventing unsupported steps.

## Steps

1. **Name the reaction class** (SN1/SN2, E1/E2, addition, redox, catalytic cycle, acid-base, …) and the conditions that matter (solvent polarity, acid/base, temp, catalyst).
2. **List species roles**: substrate, nucleophile/electrophile, leaving group, catalyst, solvent participation.
3. **Step sequence**: each elementary step — electron flow in words (and KaTeX when useful); intermediates; rate-determining step if known.
4. **Selectivity**: regio / stereo / chemo — what favors the observed path vs alternatives.
5. **Sanity checks**: charge balance per step; atom balance overall; unstable claims need a named assumption.
6. **Shared notes (optional)**: if holding a multi-step problem across turns, keep the reaction and steps as rows in a shared notes board; do not dump the whole session.

## Do not

- Invent experimental yields, spectra, or literature citations.
- Provide actionable illicit/weaponization synthesis detail.
