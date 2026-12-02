---
name: epistemology-routing
description: >-
  Use first when an epistemology ask arrives and the topic is unclear — routes
  to knowledge, justification, skepticism, sources, social epistemology, or
  science of knowledge.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Epistemology skill routing

Use when an epistemology question arrives and the right submodule is unclear. Prefer **one** primary skill; combine only when the ask clearly spans domains.

## Route

| Ask | Skill |
|-----|--------|
| What is knowledge? JTB, Gettier, analyses, knowing-how | [epistemology-knowledge](../epistemology-knowledge/SKILL.md) |
| Evidence, reasons, foundationalism, coherentism, reliabilism, internalism/externalism | [epistemology-justification](../epistemology-justification/SKILL.md) |
| Skeptical hypotheses, closure, undercutting doubt, responses to skepticism | [epistemology-skepticism](../epistemology-skepticism/SKILL.md) |
| Perception, memory, introspection, a priori reason, testimony as sources | [epistemology-sources](../epistemology-sources/SKILL.md) |
| Disagreement, testimony social, epistemic injustice, group belief | [epistemology-social](../epistemology-social/SKILL.md) |
| Induction, confirmation, underdetermination, theory choice, scientific method | [epistemology-science](../epistemology-science/SKILL.md) |
| Reconstruct or pressure-test an epistemic argument | [epistemology-argument](../epistemology-argument/SKILL.md) |
| Intellectual virtues, credit for knowledge, virtue reliabilism/responsibilism | [epistemology-virtue](../epistemology-virtue/SKILL.md) |

## Defaults

- Lead with the claim under discussion, then definitions, then arguments for/against.
- Mark contested theses as contested; do not present one school as settled fact.
- Prefer precise terms (warrant, entitlement, defeaters, closure) over vague “proof”.
- When the user wants a stance, argue it; when they want mapping, map without forcing a winner.
- Language: follow the user (zh-TW when they write Chinese).

## Output shapes (pick one)

1. **Map** — positions + key moves + open problems  
2. **Drill** — one argument reconstructed premise-by-premise  
3. **Compare** — two views on the same question, steelmanned  
4. **Apply** — use a framework on the user’s case (belief, policy, science claim)
