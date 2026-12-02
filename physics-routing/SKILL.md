---
name: physics-routing
description: >-
  Use first when a physics question arrives and the format is unclear — routes
  to problem-solve, concept explain, lab framing, a shared notes board, constrained
  surrogates, analytical mechanics, or math hygiene.
metadata:
  pattern: pipeline
  version: "1.0.2"
---
# Physics skill routing

Use when a physics ask arrives and the format is unclear. Prefer one primary skill; do not invent data, citations, or measured values. A notes board is working memory, not a substitute for reasoning.

## Route

| Ask | Skill |
|-----|--------|
| Worked problem, derivation, free-body / circuit / energy calculation | [physics-problem-solve](../physics-problem-solve/SKILL.md) |
| Concept, intuition, "why", teaching-level explanation | [physics-concept-explain](../physics-concept-explain/SKILL.md) |
| Lab hazards, apparatus, PPE, high-voltage / laser / cryogen / radiation framing | [physics-lab-framing](../physics-lab-framing/SKILL.md) |
| Hold systems/symbols/equations/claims across turns or hand them to another bot | a shared notes board (if your team has one) |
| Physics-consistent learned surrogate / constrained NN / MILP or KAN embed | [physics-constrained-surrogate-routing](../physics-constrained-surrogate-routing/SKILL.md) |
| Analytical-mechanics / Lagrangian / Hamiltonian / control framing of a system | [analytical-mechanics-propose](../analytical-mechanics-propose/SKILL.md) |
| Heavy KaTeX / GitHub math render failures | [github-katex-math-hygiene](../github-katex-math-hygiene/SKILL.md) |
| Experiment design / falsifiable claims vs theory | scientific-method-first-principles (cursor-user-skills pack; `~/.cursor/skills` or `~/.claude/skills`) |
| Feedback loops, stability, dynamic systems control | control-theory-planner (cursor-user-skills pack; `~/.cursor/skills` or `~/.claude/skills`) |

## Domain cues (still pick a skill above)

- **Mechanics**: kinematics, Newton's laws, energy/momentum, rigid body, oscillations
- **EM**: electrostatics, circuits, magnetostatics, Maxwell, waves
- **Thermo / stat mech**: laws, cycles, entropy, ensembles
- **Waves / optics**: interference, diffraction, geometric optics, polarization
- **Quantum**: operators, wells, spin, perturbation (textbook level unless asked deeper)
- **Relativity**: SR kinematics/dynamics; GR only when clearly requested

## Defaults

- Language: follow the user (zh-TW preferred when they write Chinese).
- Show symbols and units; never invent experimental numbers, constants beyond standard CODATA-class values you actually know, or citations.
- Dual-use (weaponization, clandestine nuclear/EMP detail): refuse; stay at high-level textbook education only when clearly academic.
- Prefer KaTeX `\(...\)` / `$$...$$` for equations in chat.
- Working notes across turns or bots: a shared notes board; MemNet only for graphs/models.
- Surrogate / MILP skills never mint product assay SHALLs (locked assay / product coefficients).

## Related (not duplicated here)

`analytical-mechanics-propose`, `github-katex-math-hygiene`, `mcp-latex`, `academic-report-generator`, `risk-assessor`, `mcp-memnet`, `memnet-format`, `memnet-multitask`.
