# 6-Week Plan — QuickFix (Figma interactive prototype)

Riley Tanaka | 2026-09-08 | Project track: Figma design (Sub-track A — Interactive prototype)

---

## Goal

You will ship an interactive Figma prototype for *QuickFix* — a phone app for Grade 7–9 students who get stuck on homework. The user takes a photo of a math or science problem; the app shows a step-by-step hint walkthrough (not just the answer). The prototype has 5 connected screens with click-through interactions, hosted as a public Figma share link.

*Sharpened from your input because "make a Figma thing" didn't name the screens, the interactions, or the hand-off format.*

---

## Success criteria

- 5 distinct screens exist: Home, Capture, Result, Hint Walkthrough, History.
- A first-time viewer can click from Home all the way to History without using their keyboard.
- Hint Walkthrough screen has at least 3 hint steps that show progressively (not all at once).
- The prototype uses at least 3 components (re-usable elements like buttons or cards).
- The Figma share link is set to "Anyone with the link can view" and works in an Incognito browser.

---

## Skill inventory

### Have

- Comfortable making graphics in Canva (transferable visual judgment).
- Phone-savvy — you understand what makes a mobile interaction feel natural.
- Have used Figma's "view" mode before to look at someone else's file.

### Need

- Figma frames vs. groups vs. sections (you marked unsure on the prereq quiz).
- Auto-layout — never used.
- Components — never made one.
- Prototype connections — never wired any.
- Sharing a Figma file as "Anyone with the link" public.
- Sketching a flow on paper before opening Figma. (added — most novices skip this and waste W2 redoing screens.)

---

## Foundational practice schedule

**Platform:** Figma's official YouTube + Help Center (one platform, used heavily).

- 20 min/day, 5 days/week.
- W1: "Figma for Beginners" YouTube series (eps 1–4) covering frames, basic shapes, and the Figma interface.
- W2: Auto-layout tutorial + Components tutorial from the Help Center.
- W3: Prototyping mode tutorial — wiring connections between screens.
- W4: Pause foundational practice — focus on user testing and design critique.
- W5: "Sharing & permissions" Help Center article + a 10-min DesignCourse video on visual hierarchy.
- W6: Pause — focus on shipping the share link and the demo recording.

---

## Six weeks at a glance

| Week | Focus | Friday artifact |
|------|-------|-----------------|
| W1 | Figma basics + flow on paper | A paper sketch of all 5 screens (numbered, with arrows showing the user's path) + a Figma file with one screen drawn from frames |
| W2 | Low-fidelity wireframes in Figma | All 5 screens in Figma at low fidelity (boxes + placeholder text, no real visual design yet) |
| W3 | High-fidelity design *(mid-point checkpoint)* | All 5 screens visually designed with real colors, type, and content. No prototype connections yet |
| W4 | Prototype connections + evaluation cycle | Screens wired together (Home → Capture → Result → Hint Walkthrough → History) AND AI critique + peer review + user test all completed |
| W5 | Refinement | Top-3 changes from W4 applied; components refactored so changes propagate; second peer playtest done |
| W6 | Ship | Public Figma share link + 30-second screen recording walking through the prototype + portfolio entry |

---

## Mid-point checkpoint (Week 3 review)

**When:** Thursday of Week 3, end of class.

**Trigger condition:** *"If by Friday of Week 3 I do not have all 5 screens visually designed in Figma (real type, real colors, real content), I will cut the History screen entirely. The final prototype will ship with 4 screens, and Week 4's prototype-wiring will use the simpler 4-screen flow."*

**Fallback plan if triggered:**
- W4: Wire prototype with 4 screens (Home → Capture → Result → Hint Walkthrough → back to Home). Run the three-source evaluation cycle on the 4-screen version.
- W5: Apply the top-3 changes. The cut History screen becomes a "stretch dream" — explain in the presentation what you would have built next.
- W6: Ship 4-screen version. Update goal in plan to reflect the cut.

---

## Risks + mitigations

1. **Risk:** You spend W1 trying to make the screens look pretty before the flow makes sense.
   **Mitigation:** Hard rule — no colors, no fonts, no images in W1. Just boxes labeled "button" or "header." Use placeholder gray rectangles for everything visual.

2. **Risk:** Auto-layout breaks your whole frame the first time you turn it on.
   **Mitigation:** Watch the Help Center auto-layout tutorial *before* you use it on real work. Then test it on a throwaway frame.

3. **Risk:** Prototype connections look right in edit mode but break in Present mode.
   **Mitigation:** Click "Present" (the play button, top-right) at the end of each session in W4 to test. Catching breakage same-day is 10× cheaper than catching it in W6.

4. **Risk:** User test in W4 reveals the Hint Walkthrough doesn't make sense without instructions.
   **Mitigation:** Don't redesign mid-test. Add a one-line on-screen instruction at the top of the Hint Walkthrough screen. Defer mechanic redesign to "stretch dream."

5. **Risk:** The public share link doesn't actually work for someone outside your school's Google account.
   **Mitigation:** Test the share link in an Incognito/private browser window in **W5**, not W6. If it doesn't work, switch to "Anyone with the link" public sharing — you may need to ask the teacher to enable it.

---

## Peer reviewer + evaluation plan

**Peer reviewer:** Devon Mensah. Devon is doing a vanilla-web project, so they'll bring fresh eyes to your design (different toolset, different thinking).

**Evaluation cycle in Week 4:**
- **AI critique (Mon):** Paste your Figma share link + iteration log into Claude or Copilot Chat using the W4 critique prompt. Ask the AI to walk through the prototype as if it were a confused user. Captured in `evaluations/ai_critique.md`.
- **Peer review (Tue):** 15-minute protocol with Devon. They click through the prototype with no help, then answer three structured questions. Captured in `evaluations/peer_review.md`.
- **User test (Wed):** One Grade 7 or 8 student you don't know well. They click through for 5 minutes; you watch silently. Captured in `evaluations/user_test.md`.

The three sources should produce *different* findings.

---

## Final delivery commitment

**Ship date:** Friday, October 23, 2026 (Friday of Week 6).
**Format:** Public Figma share link + a 30-second screen recording (Loom or QuickTime) walking through the prototype, embedded in the portfolio.
**Audience:** ADST 10 class + teacher. Share link is public, so anyone you send it to can click.

---

## Scope cuts — NOT doing

These are commitments. They cannot be added back during the project without cutting something else first.

- I am NOT writing any code. This is design only.
- I am NOT designing onboarding screens (sign-up, log-in, tutorial overlay).
- I am NOT designing for tablet or desktop — phone screen size only.
- I am NOT building dark mode.
- I am NOT designing settings or profile screens.

---

## Stretch dreams — PARKING LOT — NOT IN PLAN

These are NOT in the plan. They cannot be promoted into the plan in W1–W4.

- A 6th screen for "Saved hints" so the user can favorite explanations.
- An animated transition between Capture and Result.
- A second hint style (visual diagram instead of text steps).
- A short pitch deck explaining the product to a hypothetical investor.

---

## Open questions for you

1. Your "Need" list shows 5 unchecked Figma prereq boxes — that's basically every Figma skill. Have you committed to spending W1's foundational practice (20 min/day) entirely on Figma basics, or were you planning to start design work in parallel? The plan above assumes basics-first; confirm or push back.

2. Devon does vanilla web, which is a great fresh-eyes pairing — but their project schedule may have its own W4 evaluation needs. Have you and Devon coordinated W4 calendar time, or is "I'll grab Devon Tuesday" still aspirational?

3. The 30-second screen recording is in W6 (Wednesday). Have you ever recorded your screen before, on any device? If not, add a 15-min "test screen recording" task to W5 Friday so it doesn't become a hidden W6 blocker.

---

## Self-assessment

- Criterion 1 (Goal clarity): **Proficient** because the goal names a specific shipped artifact (5 screens, public share link, 30-sec recording) and the delivery surface is named.
- Criterion 2 (Plan specificity): **Proficient** because each Friday artifact in "Six weeks at a glance" names a finished thing (e.g., "All 5 screens in Figma at low fidelity") and the master is short enough to re-read every week.
- Criterion 3 (Foundational practice): **Proficient** because Figma's YouTube + Help Center is mapped directly to the unchecked prereq boxes; the schedule pauses appropriately in W4 and W6.
- Criterion 4 (Risk + mid-point): **Proficient** because risks are Figma-specific (auto-layout breakage, present-mode quirks, share-link permissions) and the mid-point trigger forces a real choice (cut History entirely).
- Criterion 5 (Scope discipline): **Extending** because Scope cuts has 5 specific commitments AND Stretch dreams has 4 named temptations clearly labeled as parking lot.
- **Overall:** **Proficient** (lowest of the five).
