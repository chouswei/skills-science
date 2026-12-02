---
name: analytical-chemistry-data-quality
description: >-
  Use for analytical calculations, precision vs accuracy, random error, and
  basic statistical evaluation (Skoog ch. 2–5).
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Analytical chemistry — data quality (Skoog Part I ch. 2–5)

Handle analytical calculations and measurement quality: units/stoich for assays, precision vs accuracy, random error, and basic statistical evaluation.

## When (chapters)

- Ch. 2 Calculations used in analytical chemistry  
- Ch. 3 Precision and accuracy  
- Ch. 4 Random errors  
- Ch. 5 Statistical data treatment and evaluation  

## Steps

1. **Define the quantity** and unit path (mass ↔ mole ↔ concentration ↔ titre).
2. **Propagate** only with stated uncertainties; if none given, say what is missing.
3. **Precision vs accuracy**: repeatability/reproducibility vs bias to a true/reference value.
4. **Error model**: random vs systematic; do not invent σ.
5. **Stats**: mean, s, CI, t/F/Q tests only when data + assumptions are supplied; name the test.
6. **Report**: value ± uncertainty (definition stated) or TBD table.

## Do not

- Invent confidence intervals or outlier rejections without data.
- Confuse %RSD with bias.
