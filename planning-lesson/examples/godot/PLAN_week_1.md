# Week 1 — Set up + research

September 8–12, 2026 | Friday artifact (from master plan): Godot project running in browser; character moves left/right and jumps on a single platform; paper sketch of Level 1.

---

## Focus

Week 1 is about removing every excuse you might have to procrastinate in W2. By Friday, you should be able to open Godot, hit Play, and see something move. You should be able to commit code without thinking about it. You should know what Level 1 looks like on paper. None of this is "real work" yet, but the cost of skipping it is hours of friction every day for the next five weeks.

---

## Daily plan

### Monday

- Install Godot 4.x from godotengine.org and confirm it opens (15 min).
- Install GitHub Desktop. Sign in. Create a new local repository called `lighthouse-keeper`. Publish it to GitHub as a private repo (15 min).
- In Godot, create a new project inside the `lighthouse-keeper` folder. Make a single empty scene called `Main.tscn` and save it. Commit and push to GitHub via GitHub Desktop with the message `w1 mon — project init` (15 min).
- Watch GDQuest "Make Your First 2D Game" episode 1 (10 min).

### Tuesday

- Watch GDQuest "Make Your First 2D Game" episode 2 (15 min).
- In your project, recreate the demo scene from episodes 1–2 from scratch (don't copy the code — type it). Get a sprite to appear and respond to arrow keys (40 min).
- Commit and push: `w1 tue — moving sprite` (5 min).

### Wednesday

- Watch GDQuest episodes 3–4 (20 min).
- Add a single platform to the scene. Get the character to land on it and stop (no double jump yet — just basic jump) (35 min).
- Commit and push: `w1 wed — first jump` (5 min).

### Thursday

- On paper (or in a free tool like Excalidraw), sketch Level 1's layout: where the character starts, where they end, the one obstacle that introduces jumping. Photograph the sketch and save it to your repo as `design/level_1_sketch.jpg` (30 min).
- Re-watch GDQuest episode 4 to make sure your jump matches what was taught (10 min). If yours feels different, that's fine — note the difference in `design/notes.md`.
- Commit and push: `w1 thu — level 1 sketch + notes` (5 min).

### Friday

- Final polish on your Monday–Thursday work. The character should move left/right and jump cleanly on a single platform with no errors in the Godot console (20 min).
- Take a 10-second screen recording of you playing the scene. Save as `evidence/w1_demo.mp4` (10 min).
- Commit and push: `w1 fri — END OF WEEK 1` (5 min).
- Optional: 15 min of foundational practice (Brilliant: variables and conditionals lesson).

---

## Friday artifact

Restated from master plan: *Godot project running in browser; character moves left/right and jumps on a single platform; paper sketch of Level 1.*

What "done" looks like:

- The Godot project opens in Godot 4.x without errors.
- Pressing Play shows your character on a platform.
- Arrow keys move the character left and right.
- Spacebar (or your chosen jump key) makes the character jump and land on the platform.
- A paper sketch of Level 1 exists in `design/level_1_sketch.jpg`.
- A 10-second screen recording exists in `evidence/w1_demo.mp4`.
- The repo has commits for each of Mon, Tue, Wed, Thu, Fri.

> Note: The master plan's Friday artifact says "running in browser" but the W1 daily plan above doesn't include HTML5 export. That's intentional — getting a browser export working takes time and isn't needed until W6. For W1, "running in Godot" is enough. Confirm with your teacher whether to ship the HTML5 export earlier; otherwise leave it for W5.

---

## Evaluation moment

Self-check, end-of-week. Should take under 30 minutes.

- Open the project. Hit Play. Confirm the character moves and jumps with no console errors.
- Watch your `w1_demo.mp4` recording. Does the movement *feel* OK? It doesn't have to be perfect — that's W2's focus.
- Show the paper sketch to your peer reviewer (Daniel). Ask one question: *"Can you tell where the character starts and ends?"* If no, redraw it before Monday.
- Note any concerns in `design/notes.md` for W2 to address.

---

## Foundational practice this week

- **GDQuest** (20 min/day, 5 days/week): "Make Your First 2D Game" episodes 1–4. The episodes are linked from gdquest.com or searchable on YouTube as "GDQuest Make Your First 2D Game ep 1" etc.
- **Brilliant** (15 min/day, 5 days/week): "Programming with Python" — lessons on variables, types, conditionals (the first 4 lessons of the course). Skip if you're already comfortable with these.

---

## What you said you'd cut (reminder)

These are still binding this week. If you feel the urge to add one, you must cut something else first — and update the master plan before doing so.

- I am NOT building a save/load system.
- I am NOT building a level editor.
- I am NOT building enemy variations beyond the one walking enemy.
- I am NOT supporting touch controls or mobile.
- I am NOT writing a story or cutscenes — the storm and the lighthouse are atmosphere, not narrative.

---

## Dependencies on prior week

This is Week 1 — there is no prior week. Pre-class checks instead:

- Godot 4.x can be installed on your laptop (no admin permission issues). If your school laptop blocks installation, contact your teacher Monday morning.
- You have a GitHub account. If not, the Monday "Install GitHub Desktop" step includes account creation.
- You have a free 5-min slot Thursday to recruit Daniel as your peer reviewer (or already confirmed in your master plan).
