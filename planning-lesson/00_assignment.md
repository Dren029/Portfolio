# Assignment — Build Your 6-Week Plan

**Class:** ADST 10 — Media Design
**Time:** One class period (~75 minutes)
**Submitted to:** Your portfolio page

---

## What you're doing today

By the end of class, you will have a **plan folder** uploaded to your portfolio with two files:

- **`PLAN_master.md`** — the high-level plan for your whole 6-week project.
- **`PLAN_week_1.md`** — the daily plan for next week (Week 1).

You won't write either file yourself. You'll **prompt an AI to write them for you** — but only after you've done the thinking that makes the AI's output useful. The thinking goes into `01_input_template.md`. The AI just types.

This is a one-period lesson. The plan you generate today is the working document you'll execute for the next six weeks.

---

## What you're shipping

A folder structure like this:

```
plan/
  PLAN_master.md           ← made today
  weeks/
    PLAN_week_1.md         ← made today
    (PLAN_week_2.md ... PLAN_week_6.md generated later, one per week)
```

The **master file** has 13 sections (header, goal, success, skills, foundational practice, six-weeks-at-a-glance table, mid-point checkpoint, risks, peer review, delivery, scope cuts, stretch dreams, open questions). It's the contract for the whole project.

The **week file** has 8 sections (header, focus, daily plan Mon–Fri, Friday artifact, evaluation moment, foundational practice, scope cuts reminder, dependencies). It's your day-by-day plan for one week.

Full specs:

- `04a_master_structure.md` — what good `PLAN_master.md` output looks like.
- `04b_weekly_structure.md` — what good `PLAN_week_N.md` output looks like.

Read both before you start.

---

## How the period is structured

| Time | What you're doing |
|---|---|
| **0–5 min** | Teacher intro. Open the master exemplar (`examples/<your-track>/PLAN_master.md`) and the master structure spec (`04a_master_structure.md`) so you know what good looks like. |
| **5–25 min** | Open `01_input_template.md` (in VS Code: **File → Open Folder**, pick `planning-lesson`, then click the file in the file tree on the left). Fill in all 14 fields. This is the most important 20 minutes of the period — vague inputs make a vague plan. |
| **25–30 min** | Open `03_platforms_picker.md`. Pick 1–2 platforms for daily foundational practice. Update field 7 of your input template. |
| **30–48 min** | Open `02_master_prompt.md`. Follow the steps to paste the prompt + your filled template into Copilot Chat (Agent mode) or your AI of choice. Replace the placeholder contents of `plan/PLAN_master.md` with the AI's output. |
| **48–58 min** | Read your `PLAN_master.md` against `04a_master_structure.md`'s self-check. Send 1–3 follow-up requests to the AI to fix anything vague, generic, or thin. |
| **58–70 min** | Open `02b_weekly_prompt.md`. Generate Week 1's plan. Replace the placeholder contents of `plan/weeks/week_1/PLAN_week_1.md` with the AI's output. Quick self-check against `04b_weekly_structure.md`. |
| **70–75 min** | Add the self-assessment block (see `06_rubric.md`) to the bottom of `PLAN_master.md`. Save. Upload the `plan/` folder (both files) to your portfolio. Confirm it's live. |

If you finish early, see "Extensions" below.

---

## The five project tracks

Your plan has to be tied to a **build artifact** — something you ship at the end of six weeks. Pick one:

- **Figma design.** A Figma file shipped as a public share link. Two sub-tracks: (A) an interactive prototype of an app — multi-screen Figma file with click-through interactions, no code; or (B) a marketing-site mockup plus a small design system (colors, type scale, components), with a 1-page design rationale.
- **Godot game.** A 2D or 3D game. Final delivery is typically an itch.io page (browser-playable HTML5 export) and a short trailer.
- **Lovable app + product marketing.** A vibe-coded web app on Lovable, plus the marketing assets (landing-page copy, screenshots, social graphics) you'd need to launch it.
- **Website in VS Code (vanilla JS/CSS/HTML).** A multi-page static website built by hand in VS Code using only HTML, CSS, and plain JavaScript — no framework. Preview in a browser via VS Code's Live Preview extension. No terminal needed.
- **Student-proposed.** Something else, approved by the teacher. Bring a one-sentence pitch to the start of class.

You commit to your track in the input template. Switching tracks after Week 2 is hard but possible — see "Risks" in your master plan.

---

## Why we're doing it this way

You'll write prompts like the ones in `02_master_prompt.md` and `02b_weekly_prompt.md` for the rest of this project. Today's lesson is a small dose of the same skill — turn fuzzy thinking into a specific input, run it through an AI, then critique what comes back.

The master plan is also your **mid-project anchor**. In Week 3, you'll come back to it and decide whether you're on track. In Week 4, your peer reviewer will read it. In Week 6, your final presentation refers back to it. A vague master is a vague Week 3 conversation. A specific master is a useful one.

Keeping the master high-level and generating weekly files separately means each weekly file gets shaped by what *actually happened* the previous week — not by what you guessed in Week 0.

---

## Hard rules

1. **The plan must be your own thinking.** The AI types; you decide. If a section feels generic, push back on the AI until it isn't. If you can't tell whether a section is yours or the AI's, that's a sign you didn't push hard enough.
2. **No scope creep.** The Scope cuts and Stretch dreams sections in your input template are commitments. The AI will reproduce them in the master plan. They are binding for the next six weeks. You can't add a stretch dream into Week 2 just because you got excited.
3. **Use only the curated platform list** for foundational practice (or a justified outside choice with teacher approval).
4. **The peer reviewer must be a real classmate who has agreed.** "TBD" is not a name.
5. **The final files are plain markdown** — no front-matter, no HTML, no special formatting. Save as `PLAN_master.md` and `PLAN_week_1.md`.
6. **Submit by end of class.** Late submissions can be revised, but this is meant to be a one-period activity.

---

## How you're assessed

Five criteria, each rated on the BC proficiency scale (Emerging / Developing / Proficient / Extending):

1. **Goal clarity** — does your goal name a specific, shipped thing?
2. **Plan specificity** — could a substitute teacher tell you what to do tomorrow from your Week 1 file?
3. **Foundational practice integration** — does your daily commitment actually close your "Need" gaps?
4. **Risk awareness + mid-point checkpoint** — are your risks specific, and is the mid-point trigger real?
5. **Scope discipline** — do your Scope cuts and Stretch dreams sections show real commitment to *not* doing more than fits?

Full rubric in `06_rubric.md`. **Aim for Proficient on all five.** The overall mark is the lowest of the five — you can't be Proficient overall with one Emerging criter