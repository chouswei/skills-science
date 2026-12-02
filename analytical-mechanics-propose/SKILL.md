---
name: analytical-mechanics-propose
description: >-
  Use when proposing or reviewing an analytical-mechanics framing for any domain
  (configuration, control u, action, caps/KKT, dissipation, gauge/Noether,
  falsifiable predictions) -- general propose skill; STM thesis is the worked
  example, not the only target.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Analytical mechanics propose

Propose applying **analytical mechanics** to a named domain -- configuration, control, action, constraints, dissipation, symmetry -- so the proposal can fail as analysis, not as vibes.

**Worked example (method transfer, not the default scope):** [llm-stm-mechanics](https://github.com/<github-owner>/llm-stm-mechanics) applied this stack to LLM short-term memory (working set \(W\) vs inventory \(S\)). For STM depth, read that repo's thesis and `playbooks/` (agent harness + debugging). This skill is the **general propose** path for any system, including STM when you want a propose card first.

Classical anchors (concepts only): generalised coordinates, discrete variational mechanics when the native state is discrete, dissipative / port-Hamiltonian form when information is destroyed, Pontryagin when the cue is a control, KKT when caps are inequalities, Noether / quotient when a rename gauge exists.

---

## When

- User asks to apply analytical mechanics / Lagrangian / Hamiltonian / control-theoretic framing to a topic
- Need a **propose** (model sketch + predictions + firewalls) before implementation
- Reframing a fuzzy "memory / cache / pipeline / agent / market / robot / protocol" problem as trajectory + control

## When not

- Pure product MemNet install / wire grammar -- use `mcp-memnet` / `memnet-format`
- Inventing product fields (coverage, lambda, momentum-on-wire) from analysis symbols
- Claiming a SemVer cut because an analogy exists
- Replacing the full STM thesis -- point at `llm-stm-mechanics` instead of paraphrasing the whole paper

---

## Pipeline (propose card)

Work top-down. Skip a step only if you can say why it does not apply.

### 1. Name the system and the payoff

- What is the **resident** object that actually participates in the next step? (phase / configuration)
- What is **inventory** that does not participate until loaded?
- What is **usefulness**? Prefer action along a trajectory over "bigger store" or global rank alone.

STM example: resident = \(W_t\); inventory = session graph \(S\) / corpus / weights; usefulness = action \(\mathcal{A}\) along \(W\), not dump-\(S\).

### 2. Split three roles (do not collapse)

| Role | Does | Does not |
|------|------|----------|
| **Integrator** | Maps resident state to next output | Hold inventory, invent store keys, pick the control |
| **Steering / experimenter** | Chooses control \(u\), admission, eviction / policy | Pretend the integrator "is" the memory |
| **Memory / plant** | Manifold + phase point | Emit analysis-only quantities on the product wire |

If one component does two roles, log that explicitly (e.g. experimenter picking the next cue).

### 3. Choose configuration honestly

- Native discrete? Prefer discrete Lagrangian / discrete EL on a turn / step lattice. Do not fake a smooth manifold for cosmetics.
- Continuous surrogate OK later as pedagogy or limit -- say so; do not derive product locks from the surrogate alone.
- Name generalised coordinates; derive momentum from \(L\) when you need \(p\) -- do not assert \(p\) verbally then put it on the wire.

### 4. Open vs closed

- If the system **forgets / destroys information**, use a dissipative / open form (port-Hamiltonian style). Eviction is a force / resistive channel, not a silent second retrieval verb.
- Continuous dissipation account \(R\) is not automatically a second discrete channel on the hard window -- say which update is native.

### 5. Controls and inequality caps

- Map product cues / knobs to analysis control \(u\) once at the boundary.
- Inequality caps (window, rows, hops, rate) => hard rejects + KKT-style shadow-price **diagnostics**. Multipliers are accounts, not buyable soft knobs.
- Fail + biting multiplier => pressing the cap. Fail + slack => wrong control / wrong Shape, not "buy more \(M\)."

### 6. Decompose control surfaces (inspectability)

Separate at least:

1. **Proposal** -- what was offered
2. **Admission** -- what entered the resident set (and order)
3. **Eviction** -- what left

A global ranker may only propose. Collapsing surfaces fails debug.

### 7. Symmetry / gauge

- What renames or re-labelings must leave observables unchanged? Physical state lives in a quotient; identity-by-name is often a gauge anomaly.
- What must **not** be washed out (e.g. admission order)? Do not enlarge the gauge group to hide physical order.

### 8. Instantiations (one phase space, different controls)

List 2--4 real controls on the **same** phase space (e.g. local Shape load vs dump retrieval vs eviction policy). Compare at matched quality, not "dump has more gold so loses."

### 9. Falsifiable predictions

State 1--3 predictions with a protocol that can FAIL. Prefer:

- Cost / action comparison under matched quality
- Cap multiplier detects wrong Shape
- Rename / gauge invariance of observables

Preregister coefficients before held-out outcomes. No same-run fit then celebrate.

### 10. Firewalls (emit this block)

For every analysis symbol, say whether it is:

- allowed on the product wire, or
- analysis-only (must not become a field / verb / soft cap)

Typical bans unless the domain proves otherwise: dump-inventory as "memory API"; emitting \(p\) / coverage / \(\lambda\) / \(m\) on the read wire; learned ranker absorbed into the recall primitive; identity-by-name merge.

---

## Emit shape (always)

Return a short **propose card**:

1. System one-liner (resident vs inventory; usefulness)
2. Role split
3. Configuration + discrete/continuous honesty
4. Controls \(u\) + caps
5. Three surfaces
6. Gauge / symmetry claim
7. Instantiations compared
8. Predictions + fail protocols
9. Firewalls
10. Open questions / what is analysis-only

Keep math light in the card; put equations only when they name a real lock. Point to `llm-stm-mechanics` when the user wants the full STM derivation.

## Quality bar

- Accurate to classical AM vocabulary; do not rename Lagrangian as a product selector
- Precise: every symbol is resident, inventory, control, or analysis-only
- Low noise: no SemVer claim from analogy
- Coherent: one phase space across instantiations
- Positive framing: say what to measure next

British English. ASCII punctuation in skill-consumed English (`--`, `->`).
