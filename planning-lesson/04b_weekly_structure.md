# What Each `PLAN_week_N.md` Should Contain

> This is the spec for a **weekly plan** — the detailed, day-by-day plan for one week of your project. You generate one of these per week using `02b_weekly_prompt.md`, the day before each week starts.
>
> Each weekly file is **one markdown document** for that whole week. We don't break it down into one file per day — the weekly file holds Monday through Friday in one place.

---

## Required sections (in order)

### 1. Header

- Title: `# Week N — [focus phrase]`
- One line: dates this week covers | the Friday artifact (verbatim from `PLAN_master.md`'s "Six weeks at a glance" table).

### 2. Focus

- One short paragraph (3–5 sentences) on what this week is about and why.
- Connects back to the Goal in the master plan.

### 3. Daily plan

Five subsections — `### Monday` through `### Friday`. Each day has:

- 2–4 bullets of specific actions.
- Each bullet starts with a concrete verb (not "explore," not "develop").
- Each bullet has a time estimate in parentheses, e.g. *(20 min)*.
- The day's total time fits roughly in your daily commitment.

> **Why no weekend?** Most students don't reliably work weekends. If your daily commitment is "5 days/week," the plan should fit Mon–Fri. If you do work weekends, treat them as catch-up time, not part of the plan.

### 4. Friday artifact

- Restates the Friday artifact from the master plan.
- Adds 3–5 bullets describing what "done" looks like for this artifact this week. Specific. Observable.

### 5. Evaluation moment

- How the Friday artifact gets checked. Self-check, peer playtest, screen recording, etc.
- One paragraph or 3–5 bullets. Should be doable in under 30 minutes.

### 6. Foundational practice this week

- The exact courses/sections from the platforms named in the master plan that fit this week's focus.
- Specific URLs or video titles if known; otherwise specific course/module/section names.

### 7. What you said you'd cut (reminder)

- Restates your Scope cuts list **verbatim** from `PLAN_master.md`.
- One sentence above: *"These are still binding this week. If you feel the urge to add one, you must cut something else first — and update the master plan before doing so."*

### 8. Dependencies on prior week

- What needs to be true at the start of this week for the plan to work.
- (E.g., "Your Godot project has a working character controller from W1.")
- If something isn't true and should be, the AI flags it as a blocker and proposes 1–2 hours of catch-up at the start of Monday.

### 9. Scope warning *(only if relevant)*

The AI includes this section only if it noticed something worth flagging:

- The master plan's Friday artifact for this week introduces more than 1 new thing.
- You fell behind last week and are at risk of stacking work this week.
- Anything else worth thinking hard about before starting Monday.

If the AI included a Scope warning, **read it before Monday morning** and decide what to do.

---

## Self-check: is this a real weekly plan?

Run through this checklist before you save `PLAN_week_N.md`. **If you answer "no," send a follow-up to the AI.**

- [ ] Could I start Monday's first bullet within 5 minutes of opening this file Monday morning?
- [ ] Does each daily bullet have a verb, an object, and a time estimate?
- [ ] Does Friday's "done" criteria match the master plan's Friday artifact for this week?
- [ ] Is the foundational practice mapped to specific courses/sections, not just platform names?
- [ ] **Did the AI introduce anything that's not in the master plan?** *(Search for new feature names. If anything appears here that's not in `PLAN_master.md`, send it back.)*
- [ ] **Did the AI pull anything from the Stretch dreams parking lot?** *(Compare against your master plan's Stretch dreams list. If anything from there appears here, reject it.)*

---

## Common failure modes

These are the patterns that make weekly plans fall apart. Watch for them.

### Stacking missed work + new work

If you fell behind last week, the AI may try to plan both the missed work AND this week's new work in 5 days. **That doesn't fit.** Send it back: *"Pick one — either move missed work into this week and cut new work, or cut something from the master plan to make both fit. Don't do both."*

### Scope creep dressed as detail

The AI's biggest temptation is to be helpful by elaborating: "you could also add…" or "while you're at it, why not…". **Reject this.** The weekly file expands the master, it doesn't extend it.

### Daily plans that become weekend plans

If a day's bullets total to 4 hours and your daily commitment is 30 minutes, the AI is hoping you'll catch up on weekends. Send it back: *"Total Monday's time. It exceeds my daily commitment. Cut or move."*

### Friday artifact ≠ master plan's Friday artifact

The most important check. The master is the contract. If the weekly file's Friday artifact doesn't match the master plan's, one of them is wrong — and the master is the source of truth.

---

## What "extending" output looks like

The bar for an exceptional weekly plan, beyond the checklist:

- Monday includes a 5–10 min "set the table" task — open the right files, queue the right tutorial — so you can start the real work fast.
- Friday includes a deliberate 15-min retrospective: what worked, what didn't, what to flag for the AI when generating Week N+1.
- The "Dependencies on prior week" section includes at least one explicit check ("Confirm your collision detection works before starting Tuesday's level layout").
- The week leaves slack — a half-empty Wednesday or a light Friday — so reality has somewhere to land.
