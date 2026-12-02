---
name: analytical-chemistry-equilibria
description: >-
  Use for aqueous chemical equilibria, ionic strength, buffers, and
  multiprotic/complex equilibrium problem solving (Skoog ch. 7–9).
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Analytical chemistry — aqueous equilibria (Skoog Part II ch. 7–9)

Solve or frame acid–base, solubility, complexation, and redox equilibrium problems for analytical contexts; include ionic-strength effects when asked.

## When (chapters)

- Ch. 7 Aqueous solutions and chemical equilibria  
- Ch. 8 Effect of electrolytes on equilibria  
- Ch. 9 Solving equilibrium problems for complex systems  

## Steps

1. **Species list** and charge/mass balances (or tableau).
2. **Constants**: use only user-supplied or clearly textbook-cited K; mark activity vs concentration.
3. **Ionic strength**: Debye–Hückel / activity coefficients only with stated I and model.
4. **Simplify** with valid approximations; state when they break.
5. **Buffer / polyprotic / mixed**: stepwise; one dominant equilibrium at a time unless solving fully.
6. **Output**: equilibrium concentrations + assumptions.

## Do not

- Invent K_a, K_sp, β, or E° tables from memory as if measured.
- Skip charge balance on complex systems.
