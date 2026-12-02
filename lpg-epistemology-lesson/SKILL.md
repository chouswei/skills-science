---
name: lpg-epistemology-lesson
description: >-
  Use to write a Lesson-Plan-Generator 教案 from an epistemology design, using the repo lesson-plan template and timed beats.
---
# Write the 教案

Repo overlay on epistemology-lesson-plan: the generic skill owns the beat logic; this adds the repo template, file names, Traditional Chinese and 課綱 fields.

Use after lpg-epistemology-design. Fill `_templates/lesson-plan.md`. Traditional Chinese. ASCII file name `YYYY-MM-DD_topic-slug_lesson-plan.md` in the course `lesson-plans/` or `modules/` folder.

## Map design onto the template

- 依據: 學習表現 and 學習內容 with code plus short gloss, or 「待對照課綱」. For 04–07, also cite the co-planning direction. For 04, codes still come from the 課綱.
- 學習目標: the exit, in student language. One of the aims must be the epistemic act (judge whether the claim holds, and whether the evidence is necessary or only sufficient).
- 先備知識與常見迷思: the failing case lives here as the misconception or the broken idealisation.
- 教學流程: only the necessary beats. Default for one period:
  - 5 min, open the claim as a question
  - 10 min, textbook conditions (what must be true)
  - 10 min, the case that meets them and still fails
  - 10 min, two repairs
  - 10 min, students run a new case
  - 5 min, close: necessary / sufficient / open
  Scale times. If short, drop one repair. Never drop the failing case or the student run.
- 評量／觀察 column: what you watch for (they named a necessary condition, or they claimed sufficiency too early).
- 分化與支持, 回家／延伸: one narrower case, one wider case. No extra topics.

## Guardrails

Do not add a survey of epistemology. Do not leave 依據 blank. If the code is unknown, the marker 「待對照課綱」 is the fill.

## How the student learns, and what they think with

Required in every file; the rule lives once in lpg-epistemology-design.
