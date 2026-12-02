---
name: github-katex-math-hygiene
description: >-
  Use this when a long Markdown note with lots of math fails to render on GitHub
  ("Unable to render expression", "_ allowed only in math mode", double
  subscripts) or when preparing math-heavy Markdown for GitHub-flavored KaTeX.
metadata:
  pattern: pipeline
  version: "1.0"
---
# GitHub KaTeX math hygiene

## When
Auditing or fixing Markdown that mixes prose and TeX for GitHub blob/preview rendering (theses, design notes, equation-heavy READMEs).

## Known failure modes
1. **Span budget** -- GitHub's blob viewer roughly budgets ~750 KaTeX expressions per page. Past that, later sections cascade into "Unable to render expression" even when each expression is valid. Prefer unwrapping non-math rather than deleting real equations.
2. **Markdown eats `_`** -- underscores inside `\text{snake_case}` or bare `foo_bar` outside math become emphasis before KaTeX runs. Prefer hyphenated `\text{full-gold-keys}`, `\mathrm{camelCase}`, or backticks for identifiers.
3. **Unbraced / double subscripts** -- write `$W_{t}$`, not `$W_t_t$` patterns; brace every subscript/superscript that is more than one token.
4. **Hostile displays** -- multiline `aligned` / `bmatrix` with `\\` can break in GitHub Markdown; split into separate `$$` blocks or flatten to inline forms that preserve meaning.
5. **Macro portability** -- prefer `\neq` over `\ne` when in doubt; avoid exotic macros GitHub's KaTeX subset may reject.

## Pipeline
1. Extract every `$...$` and `$$...$$` (skip fenced code).
2. Validate with KaTeX `throwOnError` locally if available.
3. Count spans by section; if approaching ~750, unwrap version strings, plain counts, and non-symbolic letters first.
4. Rewrite failing spans with simpler TeX; keep physics/math meaning.
5. Re-check odd `$` counts per line and leftover `_` outside math.
6. Verify on the GitHub blob (or branch preview): zero `katex-error` from start through end.

## Done when
GitHub renders the file without "Unable to render expression" through the last section; real mathematics remain in TeX.
