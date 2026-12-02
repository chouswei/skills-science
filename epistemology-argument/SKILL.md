---
name: epistemology-argument
description: >-
  Use when reconstructing or pressure-testing an epistemic argument — premises,
  closure moves, defeaters, steelmanning, and repairs.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Epistemic argument work

Use when reconstructing, evaluating, or improving an argument about knowledge, justification, or belief.

## Steps

1. **Extract the conclusion** in one sentence (what epistemic status is claimed or denied?).
2. **List premises** generously; add suppressed premises the argument needs.
3. **Classify the inference**: deductive, inductive, abductive, or analogical; note if it relies on closure, KK, or uniqueness.
4. **Check local virtues**:
   - Validity / strength
   - Premise plausibility
   - Equivocation on “knows”, “evidence”, “probable”
   - Burden-shifting (who must show what)
5. **Generate defeaters**:
   - Rebutting: oppose the conclusion
   - Undercutting: block the support without affirming the opposite
6. **Steelman then critique**: best version first; only then press the weakest joint.
7. **Offer a repair** or a principled rejection — not both unless asked.

## Output template

```
Conclusion:
Premises:
(1) …
(2) …
Inference type:
Strongest objection:
Repair or reject:
```

## Hand-offs

- Deep theory behind a premise → the matching epistemology-* skill
- Writing polish for a paper → keep structure here; prose style elsewhere

## Guardrails

- Charity before demolition.
- Do not invent textual citations; if a named philosopher is claimed, mark uncertainty unless verified.
