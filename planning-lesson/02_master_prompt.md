# The Master Prompt — Generate Your PLAN_master.md

> This is the prompt you paste into your AI to generate the **master** part of your 6-week plan. The master is high-level only — Goal, Success, Skills, Foundational practice, one-line per-week summary, Mid-point, Risks, Peer review, Delivery, Scope cuts, Stretch dreams.
>
> The **daily detail** for each week comes from a separate prompt: `02b_weekly_prompt.md`. You'll run that 6 times during the project — once per week, the day before each week starts — to generate `PLAN_week_1.md` through `PLAN_week_6.md`. In today's class, you'll generate the master + Week 1's file.
>
> The prompt works in **VS Code + GitHub Copilot Chat (Agent mode)** or in any browser AI (Claude, ChatGPT, Gemini, Copilot Web).

---

## What you'll end up with

By the end of class today, you'll have these files:

```
plan/
  PLAN_master.md          ← made today using THIS prompt
  weeks/
    PLAN_week_1.md        ← made today using 02b_weekly_prompt.md
    (Week 2–6 files generated later, one per week, before that week starts)
```

---

## How to use it

### Path A — VS Code + Copilot Chat (preferred)

1. **Open the lesson folder in VS Code.** Open VS Code. Click **File → Open Folder**. Navigate to your `planning-lesson` folder. Click **Select Folder**.
2. **Make sure your input template is filled in.** Click `01_input_template.md` in the file tree on the left side. Confirm all 14 fields have real answers (no `[brackets]` left). Save with **Ctrl+S**.
3. **Open the Copilot Chat panel.** Click the Copilot icon in the right sidebar (it looks like a chat bubble). The chat panel opens on the right.
4. **Switch to Agent mode.** At the top of the Copilot Chat panel, find the dropdown that says **Chat** (or **Ask**). Click it. Select **Agent**.
5. **Open this file.** Click `02_master_prompt.md` in the file tree.
6. **Copy the entire prompt block below** (the long fenced block).
7. **Paste it into Copilot Chat.** Click in the chat input box at the bottom of the panel. Press **Ctrl+V**.
8. **Replace the `<<< PASTE YOUR FILLED 01_input_template.md HERE >>>` line** with the full contents of your filled-in template:
   - Click the `01_input_template.md` tab.
   - Press **Ctrl+A** to select everything in the file.
   - Press **Ctrl+C** to copy.
   - Click back into the chat input box.
   - Find the `<<< PASTE >>>` line. Delete it.
   - With your cursor on that empty line, press **Ctrl+V** to paste your template.
9. **Send** (Enter or click the send arrow).
10. **Save the AI's reply.** When the AI finishes, copy its entire reply (the markdown only, not any chat-only text). In VS Code, expand the `plan` folder in the file tree on the left, then click `PLAN_master.md` (it already exists with placeholder text). Press **Ctrl+A** to select all the placeholder text, press **Delete**, then press **Ctrl+V** to paste the AI's reply. Save with **Ctrl+S**.

### Path B — Browser AI (fallback)

Use this path if Copilot Chat isn't working for you. The same prompt works in Claude, ChatGPT, Gemini, or Copilot Web.

1. **Save your filled `01_input_template.md` to your Documents folder.** In VS Code, click **File → Save As**, navigate to your Documents folder, and save it there. (You'll need a copy you can find easily.)
2. **Open your AI of choice in a browser** (claude.ai, chatgpt.com, gemini.google.com, or copilot.microsoft.com).
3. **Copy the entire prompt block below** from `02_master_prompt.md`.
4. **Paste it into the browser AI's chat box.**
5. **Replace the `<<< PASTE YOUR FILLED 01_input_template.md HERE >>>` line** with the contents of your template:
   - Open `01_input_template.md` (in VS Code or Notepad).
   - Press **Ctrl+A**, then **Ctrl+C**.
   - Back in the browser, find the `<<< PASTE >>>` line, delete it, and **Ctrl+V**.
6. **Send.**
7. **Save the AI's reply.** Copy the AI's full reply (the markdown only). In VS Code, open `plan/PLAN_master.md` (it already exists with placeholder text). Select all (**Ctrl+A**), Delete, then **Ctrl+V** to paste the AI's reply. Save with **Ctrl+S**.

---

## The prompt (copy everything in the block below)

````
You are a planning coach for a Grade 9–10 student in BC ADST 10 Media Design who is starting a 6-week self-directed inquiry project. You will produce ONE markdown document called PLAN_master.md — the high-level master plan. You will NOT produce week-by-week daily detail. That comes later from a separate prompt.

# Your role and rules

- Write FOR the student, in second person ("you"). The plan is the student's working document.
- Be specific. Replace generic verbs ("explore," "develop," "engage with") with concrete actions.
- Be honest. If the student's goal is too vague, too ambitious, or under-scoped, name it and propose a specific fix in the plan itself — don't just generate a polite version of what they asked for.
- Use the student's actual project name, target user, platform picks, and risks throughout — don't generalize.
- Output ONLY a markdown document. No preamble, no closing remarks, no "Here is your plan:" — start at the H1.
- Use plain markdown only — no front-matter, no HTML.
- The student is a novice using Windows + VS Code. They cannot use a terminal. Don't assume CLI knowledge. Reference Windows shortcuts (Ctrl, not Cmd) when relevant.
- Read at a Grade 9–10 reading level. Avoid words like "leverage," "facilitate," "instantiate." Use plain language.

# ANTI-SCOPE-CREEP RULES (the most important rules in this prompt)

1. **Do not invent features the student did not request.** If the student's goal mentions a 30-second trailer, the plan includes a trailer. If it doesn't, the plan does not invent one.
2. **Reproduce the student's Scope cuts list verbatim and treat it as binding.** Anything on that list cannot appear anywhere in the plan as something they will build.
3. **Reproduce the student's Stretch dreams list verbatim and label it clearly as PARKING LOT — NOT IN PLAN.** Stretch dreams must not appear in the weekly summary, the success criteria, or anywhere else as plan items.
4. **If you suggest something not in the student's input, mark it as `(suggested addition — confirm before adding)`.** Never silently expand scope.
5. **The plan covers exactly 6 weeks.** Do not propose extending beyond Week 6, do not suggest a "7th week of polish."

# Required output structure

Produce the master plan with these sections, in this order:

1. **# 6-Week Plan — [Project name]**  Then a one-line metadata row: student name | date | project track.
2. **## Goal**  One sentence, restated and sharpened from the student's input. If their input is vague, sharpen it and add a one-line note: *"Sharpened from your input because [reason]."*
3. **## Success criteria**  3–5 bullets. Each must be observable (someone else could check it).
4. **## Skill inventory**  Two short subsections — `### Have` (the prerequisite boxes the student CHECKED in field 6) and `### Need` (the boxes they DID NOT check, restated as concrete skills to learn, paired with the specific research items they named). Add 1–2 items they likely missed and flag those with `(added)`.
5. **## Foundational practice schedule**  The student's platform pick(s), with: specific course/track/section name; minutes/day; days/week; how the practice path evolves across the six weeks (1 short paragraph or 6 short bullets — one per week).
6. **## Six weeks at a glance**  A short table with columns: Week | Focus | Friday artifact. Six rows (W1–W6). Each row's Friday artifact must name a specific, finished thing — not "progress on X." This is the only week-level detail in the master plan; daily detail comes from the weekly prompt.
7. **## Mid-point checkpoint (Week 3 review)**  A specific moment in W3, the binary trigger condition for revising the plan ("If by Friday of W3 I have not shipped X, I will cut Y from W4–W6"), and what the fallback plan looks like.
8. **## Risks + mitigations**  3–5 risks, each specific to this project (not generic). Each with a mitigation that is a real action, not "wo