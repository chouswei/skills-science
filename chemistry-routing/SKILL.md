---
name: chemistry-routing
description: >-
  Use first when a chemistry question arrives and the format is unclear — routes
  to full analytical-chemistry pack, mechanism, stoichiometry, lab safety, or
  a shared notes board (if your team has one). The MemNet skills it names are for tool
  developers only.
metadata:
  pattern: pipeline
  version: "1.0.5"
---
# Chemistry skill routing

**The MemNet skills named under Related are for tool developers only (a bot that develops the tool and cannot use Atelier or SysMLEdge); every other bot keeps notes on Atelier and graphs or models on SysMLEdge.**

Use when a chemistry ask arrives and the format is unclear. Prefer one primary skill; A notes board is working memory, not a substitute for reasoning.

## Route

| Ask | Skill |
|-----|--------|
| Analytical chemistry (any chapter / unclear which) | [analytical-chemistry-routing](../analytical-chemistry-routing/SKILL.md) |
| Mechanism, arrow-pushing, intermediates, stereochem path | [chemistry-mechanism](../chemistry-mechanism/SKILL.md) |
| Balance, limiting reagent, yield, concentration, dilution | [chemistry-stoichiometry](../chemistry-stoichiometry/SKILL.md) |
| Lab hazards, PPE, incompatibilities, waste framing | [chemistry-lab-safety](../chemistry-lab-safety/SKILL.md) |
| Hold compounds/reactions/claims across turns or hand them to another bot | a shared notes board (if your team has one) |
| Falsifiable experiment / evidence vs theory | invention-along-principles (skills-design) |
| Heavy KaTeX / GitHub math render | [github-katex-math-hygiene](../github-katex-math-hygiene/SKILL.md) |
| Analytical-mechanics framing of a chem/process system | [analytical-mechanics-propose](../analytical-mechanics-propose/SKILL.md) |

## Defaults

- Language: follow the user (zh-TW preferred when they write Chinese).
- Never invent CAS numbers, spectra, measured yields, or toxicity numbers — mark unknowns.
- Dual-use / weaponization / illicit synthesis: refuse; stay at high-level textbook education only when clearly academic.
- Working notes across turns or bots: a shared notes board; graphs and models: SysMLEdge (the MemNet route is for tool developers only).

## Related box skills (not duplicated here)

`mcp-memnet`, `memnet-format`, `memnet-multitask` (tool developers only), `mcp-latex`, `academic-report-generator`, `risk-assessor`.

## History
- 1.0.5 (2026-12-17): the experiment-design row points to invention-along-principles, which replaces the retired scientific-method-first-principles (owner card t548s2629).
- 1.0.4 (2026-12-11): MemNet mentions marked tool developers only; other bots pointed to Atelier and SysMLEdge.
- 1.0.3 (2026-12-10): the pack pointer names the split repo instead of the retired pack.
