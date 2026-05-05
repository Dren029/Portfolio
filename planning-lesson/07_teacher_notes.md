# Teacher Notes — Planning Lesson Facilitation Guide

> One-period lesson. Goal: every student leaves with a `plan/PLAN_master.md` AND a `plan/weeks/week_1/PLAN_week_1.md` uploaded to their portfolio. Below is the pre-class prep, in-period playbook, common pitfalls, and what to do with fast and slow workers.

---

## Pre-class setup

### Tech checks (do these the day before)

- [ ] Every student has VS Code installed and open. (If not — push the install guide to homework the night before, and have the Path B browser fallback ready.)
- [ ] **GitHub Copilot is enabled in VS Code AND students can find Copilot Chat in Agent mode.** Path: open VS Code → look for the Copilot icon in the right sidebar (chat-bubble shape) → click it → in the chat panel header, find the dropdown that defaults to "Chat" or "Ask" → click and select "Agent." If "Agent" isn't an option, the Copilot license tier might not include it; fall back to Path B.
- [ ] If Copilot isn't available, students have access to one of: claude.ai, chatgpt.com, gemini.google.com, or copilot.microsoft.com.
- [ ] Students can save markdown files in VS Code. Most can; the ones who can't have usually never opened a `.md` before. Show them: **File → Save As → name it with `.md` extension**.
- [ ] Students know where their portfolio lives and how to upload files to it. **This is the most common surprise blocker.** Fix it before today.
- [ ] Students know the Windows shortcuts: **Ctrl+S** (save), **Ctrl+A** (select all), **Ctrl+C** (copy), **Ctrl+V** (paste). Many do; the ones who don't will lose 5 minutes during the prompt step.

### Materials to share

- Send the `planning-lesson/` folder to students before class — Google Drive link, Microsoft Teams files, GitHub repo, or a zip on the school network. Students unzip and open in VS Code via **File → Open Folder**.
- Print one paper copy of `00_assignment.md` and `04a_master_structure.md` for each table. Some students read better on paper.

### Pre-class assignment (optional, recommended)

Ask students to come to class with **two things already in their head**:

1. A rough idea of which project track they'll pick.
2. A guess at their goal — even a vague one is fine.

This trims 5–10 minutes from the input template phase.

---

## In-period playbook

### 0–5 min — Intro

- Show the master exemplar (`examples/godot/PLAN_master.md`) on the projector. Don't read it — just scroll through it slowly so students see the shape.
- Read the goal section out loud. Then read it again with the words "specific" and "shipped" emphasized.
- Show the master structure spec (`04a_master_structure.md`). Point to the "Self-check" at the bottom.
- Show the weekly exemplar (`examples/godot/PLAN_week_1.md`) for 30 seconds — just so students see the daily detail format.
- Set the deliverable: "By end of class: `PLAN_master.md` and `PLAN_week_1.md` in a `plan/` folder, uploaded to your portfolio. The AI types; you decide. No scope creep."

### 5–25 min — Input template

This is where students do their actual thinking. Don't let them rush this.

**Where to coach:**
- Walk the room. Look for blanks in fields 3 (Goal), 4 (Target user), 5 (Success criteria), 6 (Prereq quiz + research items), 13 (Scope cuts), 14 (Stretch dreams).
- **Field 6 is the most-skipped field.** Students will tick all 5 boxes to "look ready" without thinking. Push back: *"You've never made a game and you ticked 'I've made a whole game'? Untick that and write a research item."* Honesty here saves the project. If a student has zero unchecked boxes, ask one more time — they're rarely actually ready for all 5.
- **Make sure they actually click the suggested links** in field 6, even briefly. The whole point is finding research, not pretending to know.
- For students who write "I want to make a game": ask "what kind, how many levels, and where does someone play it?"
- For students who write "everyone" as the target user: ask "name one specific person."
- For students who pick three platforms: tell them to drop one.
- **Field 13 (Scope cuts) is critical.** If a student has fewer than 3 cuts, push: "What would be cool to build that you're choosing not to?" If they truly can't think of anything, their goal is probably under-scoped — challenge it.
- **Field 14 (Stretch dreams) shouldn't be empty either.** "What did you almost include in the goal but pulled back from?" — that goes in stretch dreams.

### 25–30 min — Platform picks

- Most students need help picking from the list. Have the table-talk version of `03_platforms_picker.md` ready: "If you're doing X, default to Y."
- Watch for picks that don't match the gap (Brilliant for a CSS gap, etc.).

### 30–48 min — Run the master prompt

This is the highest-friction phase. Things will go wrong.

**Path A — VS Code + Copilot Chat (Agent mode):**
- Common issue: student didn't switch to Agent mode. The mode dropdown is in the Copilot Chat panel, at the top, near the chat input area. It says "Chat" or "Ask" by default; clicking it shows "Agent" as an option.
- Common issue: student tries to drag the template into chat instead of pasting. Tell them to open both files in tabs, copy the template, paste into chat.

**Path B — Browser AI:**
- For students whose Copilot is broken or who prefer it: claude.ai, chatgpt.com, gemini.google.com, copilot.microsoft.com.
- The exact same prompt works.

**During the wait (the AI takes 30–90 seconds):**
- Have students re-read `04a_master_structure.md`. They'll need the criteria fresh when the output lands.

**When the AI returns:**
- It will look impressive. Tell students: "Don't trust how it looks. Read the words."
- **Save flow** — this is where novices often get stuck. Path: in VS Code, right-click in the file tree on `planning-lesson` → **New Folder** → type `plan` → press Enter. Right-click on the new `plan` folder → **New File** → type `PLAN_master.md`. Paste the AI's reply. **Ctrl+S**.

### 48–58 min — Master self-check + revision

- Have students open `04a_master_structure.md` side-by-side with `PLAN_master.md`. (Right-click the master spec tab → **Split Editor**.)
- Run the self-check together as a class: "Look at your goal section. Could a stranger verify it?"
- Walk the room. Find one student whose master plan is great and one whose is generic. Show both on the projector (with permission). Make the difference visible.
- **Coach the follow-up:** revision asks should be specific. *"Section 6 — make the W3 Friday artifact a specific finished thing"* — not *"make it better."*
- **Watch for scope creep in the AI's output.** Did the AI add features the student didn't ask for? Make students search their plan for `(suggested addition` and decide deliberately what to keep.

### 58–70 min — Generate Week 1

- Students open `02b_weekly_prompt.md`.
- They paste the prompt, replace `<<< WEEK NUMBER >>>` with `1`, paste their `PLAN_master.md`, write `(this is Week 1 — there is no previous week)` for the prior-week placeholder.
- They open the placeholder `plan/weeks/week_1/PLAN_week_1.md` (already exists in the starter repo), select all, delete, paste the AI's reply, save.
- Quick self-check against `04b_weekly_structure.md`: "Could you start Monday's first bullet in 5 minutes?"

### 70–75 min — Self-assessment + portfolio upload

- Show the self-assessment block from `06_rubric.md`. Students paste it at the bottom of `PLAN_master.md` and rate themselves honestly across all 5 criteria.
- Upload to portfolio. Confirm the link works (have the student send the link to a partner, who clicks it).
- If a student is at Emerging on any criterion, that's fine — the self-assessment is honest, not aspirational.

---

## Common pitfalls + how to handle them

### "The AI added features I didn't ask for."

Good catch. The student should send a follow-up: *"Remove [feature]. It's not in my input. Treat my Scope cuts list as binding."* This is the most important moment in the lesson — students learn that AI defaults to scope creep, and they have to push back.

### "The AI gave me back exactly what I wrote."

This means the input was already specific (good!) and the AI just reformatted. The next step: ask for **additions** the AI thinks of — risks the student didn't, gaps in the skill inventory, an uncomfortable mid-point trigger. The output should *push back* on the input, not just echo it. **But these additions go through the same scope filter** — flag with `(suggested addition)` and let the student decide.

### "The AI's plan doesn't match my project."

The student's input was vague enough that the AI invented details. Show them the `(assumed — confirm with teacher)` flags. Have them push back: *"My project doesn't have X. Remove and re-plan that section."*

### "The Scope cuts and Stretch dreams sections feel forced."

For some students they will. Push: "If your goal is so well-scoped that you can't think of cuts, your goal is too small. What's the cool feature you almost included?" That goes in Stretch dreams. The Scope cuts list is the more deliberate companion: things you're saying no to so the project ships.

### "Everything looks great to me."

Likely the student didn't read carefully. Sit with them and read one section together, asking the structure-spec questions. They'll see the gaps once they slow down.

### "I picked Lovable but I don't know what to put for skills I have."

Lovable's draw is that the platform handles a lot. Push back: *"What do you know about marketing copy? About web design? About what a launchable product needs that isn't the build itself?"