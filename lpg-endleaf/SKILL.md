---
name: lpg-endleaf
description: >-
  Use in Lesson-Plan-Generator when a physics handout or figure should be
  rendered with Endleaf. Classroom cut of mcp-endleaf. Not SysML, not Overleaf.
---
# Endleaf for a physics lesson

Cut down from mcp-endleaf. A figure or a short handout PDF that students think with. Not a SysML sheet.

## When

- A plot, circuit, or one-page handout the lesson actually uses.
- Skip for a Markdown file that stays in the repo. Skip for slides that are only an outline.

## Steps

1. Read the live Endleaf guide topic getting-started, then the teaching topic if it exists. Then getPlaybook for the kind you will render. Do not invent a template id. If the list may have changed, list playbooks first. Reads do not spend a render.
2. Prefer plots, circuits, or document-shell. Do not use the sysml playbook unless the user asked for a SysML figure.
3. Send only the keys the live tool accepts. Do not send a document class, usepackage, or begin-document. The worker owns the template. Do not send Mermaid or D2. Endleaf refuses them.
4. Do not paste an API key into the skill, the prompt, or the repo.
5. Do not hardcode quotas. Read them from the guide. A failed or refused render does not get retried unchanged.
6. The figure must be what the student thinks with (the regime, the quantity, the contrast). Not decoration.

## Not this

Not the pack skill's SysML sizing rules, lanes, or fulldoc loop. Not mcp-latex, not tikz as a repo compile, not Overleaf.
