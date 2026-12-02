---
name: lpg-epistemology-routing
description: >-
  Use first when preparing materials for the Lesson-Plan-Generator physics repo and the artefact is unclear. Epistemology shapes the session; 108-curriculum gates still bind.
---
# Lesson-Plan-Generator routing

Workspace: Taiwan senior-high physics materials (教案、學習單、講義、投影片、評量). Epistemology is the spine of the session. The 108 curriculum is the gate. Do not survey epistemology. Do not invent physics or curriculum codes.

## Route

| Ask | Skill |
|-----|--------|
| What question this lesson answers, and which unit | lpg-epistemology-design |
| Fill a timed 教案 from that design | lpg-epistemology-lesson |
| 講義、學習單、評量 aligned to the same exit | lpg-epistemology-pack |

Design before the lesson file before the pack.

## Hard gates (all three)

- Write Traditional Chinese (Taiwan) unless the user asks for English source texts or a bilingual pack.
- Courses 01–03: align 課程目標、學習表現、學習內容 with `00-curriculum/` and that course `_course-goals/`. Never invent official codes. Unknown code: 「待對照課綱」.
- Course 04: curriculum goals and 學習表現 still come from the 課綱. `_coplanning/` chooses the inquiry theme only. Co-planning does not replace codes.
- Courses 05–07: read `_coplanning/AY*/direction.md` before a final aim. If it is missing, label the file a draft.
- ASCII file names only: `YYYY-MM-DD_topic-slug_type.md`. Titles and body in zh-TW.
- Prefer `_templates/` (lesson-plan, worksheet, handout, slide-outline, assessment).
- No student personal data, no exam-board secrets, no verbatim copyrighted textbook dumps.
- Folder: `01`–`03` deliver under `lesson-plans/`, `worksheets/`, `handouts/`, `slides/`, `assessments/`. `04` uses `modules/`. `05`–`07` follow that course’s layout.

## Spine (what epistemology is doing here)

Every session answers one epistemic question about a physics claim: what must be true for the claim to hold, what evidence is only sufficient for a weaker claim, and which case meets the textbook condition and still fails. Subject words stay physics. The method is epistemology.

## How the student learns, and what they think with

Every design, 教案, and worksheet must include both. Do not leave them implicit.

- How they learn it: name the path (predict, meet the failing case, repair, run a new case). At each beat say what the student does, not only what the teacher says. Prior knowledge and the likely misconception stay explicit.
- What they think with: the ideas, distinctions, or representations they must use (necessary vs merely sufficient, the regime of the model, a diagram, a quantity). The exit task requires that toolkit on a new case. A memorised slogan does not count.
