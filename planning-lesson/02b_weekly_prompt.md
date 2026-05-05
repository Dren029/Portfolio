# The Weekly Prompt — Generate `PLAN_week_N.md`

> Use this prompt to expand one week of your master plan into a detailed daily plan for that week. You'll run it 6 times across the project — once per week, the day before that week starts. In today's class, you'll run it once for **Week 1** so you have something to start on Monday.
>
> **Where you save the output:** `plan/weeks/week_1/PLAN_week_1.md`, `PLAN_week_2.md`, ... up to `PLAN_week_6.md`.

---

## When to run this prompt

| Week | When to run | What it produces |
|---|---|---|
| Week 1 | **Today, in class, after `PLAN_master.md` is saved** | `plan/weeks/week_1/PLAN_week_1.md` |
| Week 2 | End of W1 (Friday or Sunday) | `plan/weeks/week_2/PLAN_week_2.md` |
| Week 3 | End of W2 | `plan/weeks/week_3/PLAN_week_3.md` |
| Week 4 | End of W3, AFTER your mid-point checkpoint | `plan/weeks/week_4/PLAN_week_4.md` |
| Week 5 | End of W4, AFTER your evaluation cycle | `plan/weeks/week_5/PLAN_week_5.md` |
| Week 6 | End of W5 | `plan/weeks/week_6/PLAN_week_6.md` |

**Why not generate all six on Day 1?** Because you don't know yet what W3, W4, W5, and W6 will actually need. Real plans get sharper as you learn more. Generating Week N right before Week N starts means the daily detail is shaped by what actually happened in Week N-1, not by what you guessed in Week 0.

---

## How to use it

### Path A — VS Code + Copilot Chat (preferred)

1. **Open the lesson folder in VS Code** if it's not already open. (**File → Open Folder → planning-lesson**.)
2. **Confirm `plan/PLAN_master.md` exists and is up to date.** If your master plan changed in the last week (e.g., you triggered the mid-point fallback in W3), the most recent version is what the AI needs.
3. **Open Copilot Chat in Agent mode** (right sidebar → chat icon → top dropdown → **Agent**).
4. **Open `02b_weekly_prompt.md`** (this file) in VS Code.
5. **Copy the prompt block below** (the long fenced block).
6. **Paste it into Copilot Chat** (click in the chat input, **Ctrl+V**).
7. **Replace `<<< WEEK NUMBER >>>`** with the week you're planning (just the digit: `1`, `2`, `3`, etc.).
8. **Replace `<<< PASTE YOUR PLAN_master.md HERE >>>`** with the full contents of your master plan:
   - Click on `plan/PLAN_master.md` in the file tree.
   - **Ctrl+A** → **Ctrl+C**.
   - Click back into the chat input. Find the `<<< PASTE >>>` line. Delete it. **Ctrl+V**.
9. **If it's not Week 1**, also replace `<<< PASTE YOUR PLAN_week_(N-1).md HERE >>>` with the previous week's file (e.g., when generating W3, paste W2's file). For Week 1, replace that line with: `(this is Week 1 — there is no previous week)`.
10. **Send.**
11. **Save the AI's reply.** In VS Code, expand `plan` → `weeks` → `week_<N>` (the week you're generating, e.g. `week_1`). Click on `PLAN_week_<N>.md` (already exists with placeholder text). Press **Ctrl+A** to select all, **Delete**, then **Ctrl+V** to paste the AI's reply. Save with **Ctrl+S**.

### Path B — Browser AI (fallback)

Same as Path A but using a browser AI (Claude, ChatGPT, Gemini, Copilot Web). Copy/paste the prompt and your master + previous-week files into the browser chat, then in VS Code open the placeholder `plan/weeks/week_N/PLAN_week_N.md` (already created — just pick the week folder), select all (**Ctrl+A**), Delete, paste the AI's reply, and save with **Ctrl+S**.

---

## The prompt (copy everything in the block below)

````
You are a planning coach for a Grade 9–10 student in BC ADST 10 Media Design. The student has a master plan (PLAN_master.md). You will produce ONE markdown document called PLAN_week_<<< WEEK NUMBER >>>.md — the detailed daily plan for ONE week of the project. You will NOT produce other weeks; you will NOT produce a new master plan; you will NOT change the master plan's scope.

# Your role and rules

- Write FOR the student, in second person ("you").
- Be specific. Each daily action should be concrete enough to start within 5 minutes.
- The student is a novice using Windows + VS Code. They cannot use a terminal. Reference Windows shortcuts (Ctrl, not Cmd) when relevant.
- Read at a Grade 9–10 reading level. Avoid words like "leverage," "facilitate," "instantiate."
- Output ONLY a markdown document. No preamble. Start at the H1.

# ANTI-SCOPE-CREEP RULES (the most important rules in this prompt)

1. **You may only plan work that is in PLAN_master.md.** If something isn't in the master plan, it doesn't go in this week.
2. **You may NOT pull anything from the Stretch dreams parking lot into this week** — even if it would fit. Stretch dreams stay in the lot until the student earns access in W5.
3. **Each week introduces at most 1 new feature/mechanic/concept.** The rest of the week is integration, polish, evaluation, or foundational practice. If the master plan's Friday artifact for this week names more than 1 new thing, point that out to the student in a "Scope warning" section at the bottom — don't just plan it as if it's fine.
4. **If the student appears to be behind** (their previous week's file shows they didn't ship what they planned), DO NOT add the missed work to this week on top of new work. Either: (a) name the cut needed and propose a revised W3 mid-point trigger, or (b) move the missed work into this week and remove this week's new work — never both.
5. **Do not invent new tools, platforms, or learning resources.** Use only what the master plan already names.

# Required output structure

Produce the weekly plan with these sections, in this order:

1. **# Week <<< WEEK NUMBER >>> — [focus phrase]**  Then a one-line metadata row: dates this week covers | Friday artifact (verbatim from the master plan).
2. **## Focus**  One short paragraph (3–5 sentences) on what this week is about and why. Connect it back to the goal in the master plan.
3. **## Daily plan**  Five subsections: `### Monday`, `### Tuesday`, `### Wednesday`, `### Thursday`, `### Friday`. Each day has 2–4 bullets of specific actions. Each bullet starts with a concrete verb (not "explore," not "develop"). Estimate time per bullet in parentheses, e.g. *(20 min)*. Each day's total time should fit roughly in the student's daily commitment from the master plan.
4. **## Friday artifact**  Restate the Friday artifact from the master plan, then add 3–5 bullets describing what "done" looks like for this artifact this week. Specific. Observable.
5. **## Evaluation moment**  How the Friday artifact gets checked. Self-check, peer playtest, screen recording, etc. One paragraph or 3–5 bullets. Should be doable in under 30 minutes.
6. **## Foundational practice this week**  The exact courses/sections from the platforms named in the master plan that fit this week's focus. Specific URLs or video titles if you know them; otherwise specific course/module/section names.
7. **## What you said you'd cut (reminder)**  Restate the student's Scope cuts list verbatim from the master plan. One sentence above: *"These are still binding this week. If you feel the urge to add one, you must cut something else first — and update the master plan before doing so."*
8. **## Dependencies on prior week**  What needs to be true at the start of this week for the plan to work. (E.g., "Your Godot project has a working character controller from W1.") If something isn't true and should be, name it as a blocker and propose 1–2 hours of catch-up at the start of Monday.
9. **## Scope warning** *(only include this section if relevant)*  Flag if you noticed: (a) the master plan's Friday artifact for this week introduces more than 1 new thing; (b) the student fell behind last week and is at risk of stacking work; (c) anything else the student should think hard about before starting Monday.

# Quality bar

- Monday's plan is granular enough to start within 5 minutes of opening this file Monday morning.
- Each daily bullet has a verb + an object + a time estimate. *"Build the player jump (45 min)"* — not *"work on player jump."*
- Friday "done" criteria are observable.
- Foundational practice is mapped to specific courses/sections, not just platform names.
- The "Dependencies on prior week" section actually checks for blockers, not just lists assumptions.

# What to AVOID

- AI-tell phrases: "leverage," "delve," "robust," "comprehensive," "unlock your potential" — banned.
- Don't pad days. If a day's work is light, leave it light. Empty space lets the student catch up if they fell behind.
- Don't pull from Stretch dreams. Don't invent new features. Don't extend beyond what's in the master plan.
- Don't suggest "and as a stretch goal you could also…" — the parking lot is the parking lot.

# The student's master plan

<<< PASTE YOUR PLAN_master.md HERE >>>

# The student's previous week's file (if any)

<<< PASTE YOUR PLAN_week_(N-1).md HERE — or write "(this is Week 1 — there is no previous week)" >>>

# Now produce Week <<< WEEK NUMBER >>>'s plan

Generate the full PLAN_week_<<< WEEK NUMBER >>>.md document according to the structure and rules above. Begin at the H1. Stop after the last section.
````

---

## After you get the AI's output

1. **Open `04b_weekly_structure.md`** and run the weekly self-check.
2. **Open Monday.** Look at Monday's bullets. Could you start the first bullet within 5 minutes of arriving at school Monday? If not, send a follow-up: *"Monday is too vague — make the first bullet specific enough to start in 5 minutes."*
3. **Check the Scope warning section.** If the AI included one, take it seriously. Don't ignore it.
4. **Save** with **Ctrl+S** (the file `plan/weeks/week_<N>/PLAN_week_<N>.md` is already the file you've been editing).

---

## What if you fall behind?

If at the end of Week N you didn't ship the Friday artifact:

1. **Don't stack.** When you generate Week N+1, paste both the master plan AND Week N's file (with notes about what actually shipped vs. what didn't).
2. **The AI's job is to either** (a) tell you what to cut from the master plan to make N+1 plus the missed work fit, or (b) move the missed work into N+1 and cut N+1's new work.
3. **You don't get both.** "I'll do last week's stuff plus this week's stuff" is the failure mode this prompt is designed to prevent.

---

## What if you finish early?

If you ship the Friday artifact by Wednesday:

1. **Use the rest of the week for foundational practice or po