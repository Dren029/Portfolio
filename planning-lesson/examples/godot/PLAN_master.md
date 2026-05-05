# 6-Week Plan — Lighthouse Keeper (Godot platformer)

Maya Chen | 2026-09-08 | Project track: Godot game

---

## Goal

You will ship a 3-level Godot 4 platformer called *Lighthouse Keeper* — playable in a browser via the Godot HTML5 export — about a kid lighting beacons during a storm. Each level introduces one new mechanic (jump, glide, light beacon). The final delivery is a public itch.io page with the game embedded and a 30-second trailer.

*Sharpened from your input because "make a Godot game" didn't name the scope, the player's experience, or the delivery surface.*

---

## Success criteria

- A first-time player can complete Level 1 in under 90 seconds without instructions.
- Each of the three levels uses at least one mechanic that the previous level did not.
- The game runs in Chrome on a Chromebook at the school's WiFi without dropping below 30 FPS.
- A peer reviewer in Week 4 can describe what the game is "about" in one sentence after one playthrough.
- The itch.io page is live and shareable by Friday of Week 6.

---

## Skill inventory

### Have

- Comfortable in VS Code at a basic level (open files, install extensions, save).
- GDScript syntax basics (variables, if/else, functions) from a summer Godot tutorial.
- Pixel art using Aseprite — can produce simple character sprites and tiles.

### Need

- Godot's TileMap node and tile collision setup.
- Player movement that *feels good* (acceleration, coyote time, jump buffering) — currently your jump feels stiff.
- Exporting to HTML5 and uploading to itch.io.
- Recording and editing a 30-second trailer. (added)
- Basic version control with GitHub Desktop. (added — confirm with teacher; this is for keeping your work safe.)

---

## Foundational practice schedule

**Platforms:** GDQuest YouTube + Brilliant.

- **GDQuest** — 20 min/day, 5 days/week. Working through the "Make Your First 2D Game" series first, then platformer-specific tutorials.
- **Brilliant** — 15 min/day, 5 days/week. "Programming with Python" track for algorithmic thinking that transfers to GDScript.

**How the practice path evolves:**
- W1: GDQuest "First 2D Game" eps 1–4. Brilliant: variables and conditionals.
- W2: GDQuest eps 5–8 + "Platformer Movement Tricks" tutorial.
- W3: GDQuest "Tilemaps in Godot 4" + Brilliant: functions and recursion.
- W4: Pause foundational practice — focus on user-test prep and iteration.
- W5: GDQuest "Exporting to HTML5" + a YouTube tutorial on screen recording with OBS.
- W6: Pause foundational practice — focus on shipping.

---

## Six weeks at a glance

| Week | Focus | Friday artifact |
|------|-------|-----------------|
| W1 | Set up + research | Godot project running in browser; character moves left/right and jumps on a single platform; paper sketch of Level 1 |
| W2 | Player feel + Level 1 layout | Level 1 playable start to finish (roughly 30 seconds of gameplay) with good-feeling jump |
| W3 | Beacon mechanic + Level 2 *(mid-point checkpoint)* | Levels 1 and 2 both playable end-to-end with beacon mechanic introduced |
| W4 | Level 3 + evaluation cycle | Level 3 prototype playable; AI critique, peer review, and user test all completed and synthesized |
| W5 | Refinement | Top-3 changes from W4 applied; full playthrough bug-free; bug list at zero or near-zero |
| W6 | Ship | Live itch.io page with embedded build + 30-sec trailer; portfolio updated |

---

## Mid-point checkpoint (Week 3 review)

**When:** Thursday of Week 3, end of class.

**Trigger condition:** *"If by Friday of Week 3 I do not have Levels 1 and 2 both playable end-to-end with the beacon mechanic, I will cut Level 3 entirely. The final game will ship as a 2-level experience, and Week 4 will become Level 2 polish + evaluation."*

**Fallback plan if triggered:**
- W4: Polish Levels 1 and 2. Run the three-source evaluation cycle on the 2-level version.
- W5: Apply the top-3 changes. Cut Level 3 becomes a "stretch dream" — explain in the presentation what you would have built next.
- W6: Ship 2-level version. Update goal in plan to reflect the cut.

---

## Risks + mitigations

1. **Risk:** Coyote time / jump buffering implementation gets you stuck in W2.
   **Mitigation:** Set a hard 4-hour budget. If still stuck, copy GDQuest's reference implementation verbatim and move on.

2. **Risk:** TileMap collision shapes don't behave as expected (a known Godot 4 quirk).
   **Mitigation:** Have the GDQuest "Tilemaps" tutorial open the entire time you're building. If a tile doesn't collide, ask in the Godot Discord rather than debugging blind for hours.

3. **Risk:** HTML5 export breaks on Chromebook (audio or input issues are common).
   **Mitigation:** Test on a Chromebook in **W5**, not W6. Discovery in W5 means you have time to switch to a downloadable Windows build as a backup distribution method.

4. **Risk:** User test in W4 reveals the beacon mechanic is confusing.
   **Mitigation:** Don't redesign on the spot. Add a one-sentence on-screen prompt the first time the player encounters a beacon. Defer mechanic redesign to "stretch dream" status.

5. **Risk:** Trailer eats W6 entirely and you don't have time for the class presentation prep.
   **Mitigation:** Trailer is Wed–Thu, capped. If by Thursday end of class you don't have a 30-sec edit, ship a raw 60-sec gameplay clip instead.

---

## Peer reviewer + evaluation plan

**Peer reviewer:** Daniel Park. Daniel is doing a VS Code app project, so he'll bring fresh eyes (different toolset, different problem).

**Evaluation cycle in Week 4:**
- **AI critique (Mon):** Paste repo + iteration log into Copilot Chat using the W4 critique prompt. Output saved to `evaluations/ai_critique.md`.
- **Peer review (Tue):** 15-minute protocol with Daniel. He plays for 5 min without help, then answers three structured questions. Captured in `evaluations/peer_review.md`.
- **User test (Wed):** One Grade 7 or 8 student from the after-school robotics club. They play for 5 minutes; you watch and don't help. Captured in `evaluations/user_test.md`.

The three sources should produce *different* findings. If they all say the same thing, you weren't using one of them right.

---

## Final delivery commitment

**Ship date:** Friday, October 23, 2026 (Friday of Week 6).
**Format:** Live demo of itch.io page + 30-second trailer played during class presentation. Portfolio entry with the link.
**Audience:** ADST 10 class + teacher. itch.io page also public; you'll share it with friends and family.

---

## Scope cuts — NOT doing

These are commitments. They cannot be added back during the project without cutting something else first.

- I am NOT building a save/load system.
- I am NOT building a level editor.
- I am NOT building enemy variations beyond the one walking enemy.
- I am NOT supporting touch controls or mobile.
- I am NOT writing a story or cutscenes — the storm and the lighthouse are atmosphere, not narrative.

---

## Stretch dreams — PARKING LOT — NOT IN PLAN

These are NOT in the plan. They cannot be promoted into the plan in W1–W4. They are only available if core scope ships early in W5.

- A second walking enemy with different speed.
- A "lights out" challenge mode where the player has to remember the level layout.
- A leaderboard for fastest Level 1 time.
- An animated title card for the trailer.

---

## Open questions for you

1. Your "Need" list includes "version control with GitHub Desktop" — but your input doesn't say whether you've used GitHub Desktop before. If you haven't, add a 30-min "install + first commit" task to W1 Monday so it doesn't become a hidden blocker.

2. You named Daniel as your peer reviewer but didn't say whether he's confirmed. Confirm with Daniel today (or pick someone else). The reviewer is core to W4 — a "TBD" reviewer becomes "no review."

3. Your goal includes a 30-second trailer. The plan currently puts the trailer at the very end of W6 (Wed–Thu). If you've never recorded or edited video before, that's a real risk. Should the trailer become a W5 task instead, with a backup of "ship raw gameplay footage" as the W6 contingency?

---

## Self-assessment

- Criterion 1 (Goal clarity): **Proficient** because the goal names a specific shipped artifact (3-level platformer + itch.io page + 30-sec trailer) and the delivery surface is named.
- Criterion 2 (Plan specificity): **Proficient** because each Friday artifact in "Six weeks at a glance" names a finished thing (e.g., "Levels 1 and 2 both playable end-to-end" in W3) and the master is short enough to re-read every week.
- Criterion 3 (Foundational practice): **Proficient** because GDQuest closes the Godot-specific gaps and Brilliant builds the algorithmic thinking; the schedule evolves and pauses appropriately in W4 and W6.
- Criterion 4 (Risk + mid-point): **Extending** because risk #3 reflects a pre-decided scope cut moved to W5 (not W6), and the mid-point trigger forces a real choice — cutting Level 3 entirely is uncomfortable to commit to.
- Criterion 5 (Scope discipline): **Extending** because Scope cuts has 5 specific commitments and Stretch dreams has 4 named temptations — clear separation between in-plan and parking lot.
- **Overall:** **Proficient** (lowest of the five).
