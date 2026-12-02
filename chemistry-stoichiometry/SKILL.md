---
name: chemistry-stoichiometry
description: >-
  Use when balancing equations or computing limiting reagent, yield,
  concentration, or dilution.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Chemistry stoichiometry

Balance reactions and compute limiting reagent, theoretical/percent yield, concentration, and dilution with explicit assumptions.

## Steps

1. **Write the balanced equation** (or state what is missing to balance).
2. **Convert inputs** to moles (mass/MW, volume×molarity, gas law only if P/V/T given).
3. **Limiting reagent**: mole ratios from stoichiometry; name excess.
4. **Yield**: theoretical from limiting reagent; percent yield only if actual product amount is given.
5. **Solutions**: \(c = n/V\), dilution \(c_1 V_1 = c_2 V_2\); keep units consistent.
6. **Show arithmetic** briefly; flag any assumed MW or purity.

## Do not

- Fabricate molecular weights or densities — look up or ask.
- Skip unit conversion when mixing g/mL/M.
