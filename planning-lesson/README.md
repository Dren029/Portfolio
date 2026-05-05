# Planning Lesson — 6-Week Plan Generator

A one-period (~75 min) ADST 10 lesson that walks students through generating a specific, executable 6-week plan for a self-directed inquiry project. Students fill a 14-field input template, run a master prompt through an AI, then run a weekly expansion prompt to detail Week 1. They critique both outputs, then upload the resulting `plan/` folder to their portfolio.

This folder is **a downloadable starter repo** — students unzip it, open it in VS Code, and use it as their working project folder for the next six weeks.

Designed for **Grade 9–10 students using Windows + VS Code (novice level) + GitHub Copilot Chat (Agent mode)**, with a browser-AI fallback.

---

## Folder layout (after you download and unzip)

```
planning-lesson/                       (the starter repo root — open this in VS Code)
├── README.md                          (this file)
├── 00_assignment.md                   (student-facing assignment overview)
├── 01_input_template.md               (the 14-field form you fill in)
├── 02_master_prompt.md                (AI prompt → produces PLAN_master.md)
├── 02b_weekly_prompt.md               (AI prompt → produces PLAN_week_N.md)
├── 03_platforms_picker.md             (daily-practice platforms list)
├── 04a_master_structure.md            (spec for what good PLAN_master.md looks like)
├── 04b_weekly_structure.md            (spec for what good PLAN_week_N.md looks like)
├── 06_rubric.md                       (5-criterion rubric + self-assessment block)
├── 07_teacher_notes.md                (teacher facilitation guide)
├── examples/                          (reference exemplars — DON'T edit these)
│   ├── README.md
│   ├── figma/                         (Riley — interactive Figma prototype)
│   │   ├── PLAN_master.md
│   │   └── PLAN_week_1.md
│   ├── godot/                         (Maya — Godot platformer)
│   │   ├── PLAN_master.md
│   │   └── PLAN_week_1.md
│   ├── lovable/                       (Marcus — Lovable app + product marketing)
│   │   ├── PLAN_master.md
│   │   └── PLAN_week_1.md
│   └── vanilla-web/                   (Devon — vanilla HTML/CSS/JS portfolio)
│       ├── PLAN_master.md
│       └── PLAN_week_1.md
└── plan/                              (your working folder — fill these in)
    ├── PLAN_master.md                 (placeholder — replace with AI's master plan output)
    └── weeks/
        ├── week_1/
        │   └── PLAN_week_1.md         (placeholder — replace with AI's W1 daily plan)
        ├── week_2/
        │   └── PLAN_week_2.md         (placeholder — fill at end of W1)
        ├── week_3/
        │   └── PLAN_week_3.md         (fill at end of W2)
        ├── week_4/
        │   └── PLAN_week_4.md         (fill at end of W3, after mid-point checkpoint)
        ├── week_5/
        │   └── PLAN_week_5.md         (fill at end of W4, after evaluation cycle)
        └── week_6/
            └── PLAN_week_6.md         (fill at end of W5)
```

Each `week_N` folder is your workspace for that week — keep PLAN_week_N.md inside, plus any sketches, screenshots, or scratch files for that week.

---

## Quick start

**For students:** Read `00_assignment.md` first, then follow the period schedule inside it. The numbered files at the root are in the order you'll use them.

**For teachers:** Read `07_teacher_notes.md`. Pre-class checks are at the top; in-period playbook is the bulk of it.

---

## File index (lesson root)

| File | Audience | Purpose | When read |
|---|---|---|---|
| `README.md` | Both | This file. Folder overview. | Anytime. |
| `00_assignment.md` | Student | Assignment overview, period schedule, hard rules, file map. | First thing in class. |
| `01_input_template.md` | Student | 14-field markdown form. Fields 13 (Scope cuts) + 14 (Stretch dreams) are the anti-creep guardrails. | Minutes 5–25. |
| `02_master_prompt.md` | Student | The AI prompt that produces `PLAN_master.md` (high-level only). | Minutes 30–48. |
| `02b_weekly_prompt.md` | Student | The AI prompt that produces `PLAN_week_N.md` (daily detail). Run today for Week 1; later for W2–W6. | Minutes 58–70 today, then weekly. |
| `03_platforms_picker.md` | Student | Curated list of daily-practice platforms. | While filling field 7. |
| `04a_master_structure.md` | Student | Spec for `PLAN_master.md`, with self-check. | Before + after master generation. |
| `04b_weekly_structure.md` | Student | Spec for `PLAN_week_N.md`, with self-check. | Before + after weekly generation. |
| `06_rubric.md` | Student | 5-criterion rubric (BC proficiency scale) + the self-assessment block. | Before submitting. |
| `07_teacher_notes.md` | Teacher | Pre-class setup, in-period playbook, common pitfalls, fast-grading checklist. | Before + during class. |
| `examples/` | Student | Worked exemplars for all 4 tracks (Figma, Godot, Lovable, vanilla-web), each as master + Week 1. Reference only. | Whenever stuck. |
| `plan/` | Student | Your working folder. Replace placeholder contents with AI output. | All six weeks. |

---

## What students p