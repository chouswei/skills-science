---
name: analytical-chemistry-sample-prep
description: >-
  Use for real-sample strategy, sample preparation, digestion/dissolution, and
  dilution trails before measurement (Skoog ch. 33–35).
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Analytical chemistry — sample prep & real samples (Skoog Part VII ch. 33–35)

Real-sample strategy, preparing samples, and decompose/dissolve/digest before measurement.

## When (chapters)

- Ch. 33 Analysis of real samples  
- Ch. 34 Preparing samples for analysis  
- Ch. 35 Decomposing and dissolving the sample  

## Steps

1. **Problem definition**: analyte, matrix, concentration scale, required uncertainty.
2. **Workflow**: sample → preserve → prep → measure → report.
3. **Prep ops**: dry, dissolve, digest (acid/UV/fusion as specified), dilute, filter, derivatize.
4. **Volumes & factors**: track dilution; mark TBD volumes.
5. **Order**: e.g. digest → cool → colour reagents → measure → rinse — method-specific.
6. **Locks**: honor user locks (e.g. UV-only oxidise; required aqueous stocks).

## Do not

- Invent digest recipes, times, or oxidant doses.
- Require chemical oxidant stocks when method lock is UV-only.
