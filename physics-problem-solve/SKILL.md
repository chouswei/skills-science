---
name: physics-problem-solve
description: >-
  Use when solving or checking a physics homework/exam-style problem or
  derivation — free-body, energy, circuits, waves, thermo cycles, quantum
  textbook exercises.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Physics problem solve

Solve or check a stated physics problem with explicit assumptions, units, and a short sanity check. Teaching-quality steps, not a black-box answer dump.

## Steps

1. **Restate the ask** in one line: given / find / approximations (frictionless, point mass, ideal gas, steady state, …).
2. **Choose the model**: name the domain (mechanics / EM / thermo / waves-optics / QM / SR) and the governing relations (Newton II, energy, Kirchhoff, Maxwell in integral form, Schrödinger, …).
3. **Draw the structure in words**: free-body forces; circuit elements; control volume; ray/wave; Hilbert-space setup — list symbols before algebra.
4. **Equations**: write the minimal set; solve symbolically first when feasible; substitute numbers last.
5. **Units and dimensions**: check every final quantity; convert SI consistently.
6. **Limits / sanity**: zero friction, infinite mass, \(v \ll c\), high-T limit — does the answer behave as expected?
7. **Report**: boxed final answer with units; flag any assumed constant or missing datum.

## Do not

- Invent missing data (masses, \(R\), \(\lambda\), temperatures) — ask or mark symbolic.
- Skip the model choice and jump to memorized plug-in formulas when the setup is ambiguous.
- Provide actionable weaponization / illicit nuclear or directed-energy design detail.
