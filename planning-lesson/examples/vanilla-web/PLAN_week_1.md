# Week 1 — HTML basics + Home page skeleton

September 8–12, 2026 | Friday artifact (from master plan): A working Home page (`index.html`) with a heading, a paragraph, a placeholder photo, and a list of links to "Projects" and "Contact" pages (which don't exist yet — links go to 404 for now). Live Preview extension installed and working.

---

## Focus

Week 1 is the lowest-stakes week of the whole project, and it's also where most novices either set themselves up for success or sabotage themselves. By Friday, you should be able to write HTML without looking at a tutorial *for every line*, you should have Live Preview working, and you should have a Home page that works — even if it looks plain. **No CSS this week.** None. The page will be ugly. That's correct. CSS is W2's job.

---

## Daily plan

### Monday

- Open VS Code. Create a new folder on your Desktop called `portfolio` (right-click on your Desktop → New → Folder). In VS Code: **File → Open Folder** → pick `portfolio` (15 min).
- Install the [Live Preview extension by Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server) — open VS Code's Extensions panel (left sidebar, four-squares icon), search for "Live Preview", click Install on the one published by Microsoft (10 min).
- Create your first file: in VS Code, click in the file tree on the left → New File → name it `index.html`. Type in this starter and save with Ctrl+S (15 min):

  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <title>Devon's Portfolio</title>
    </head>
    <body>
      <h1>Hi, I'm Devon.</h1>
    </body>
  </html>
  ```

- Open Live Preview (Ctrl+Shift+P → type "Live Preview: Show Preview" → Enter). You should see "Hi, I'm Devon." in a panel inside VS Code (5 min).

### Tuesday

- Open The Odin Project's HTML Foundations sections 1 and 2. Read them fully, no skimming (25 min).
- In your `index.html`, add a paragraph (`<p>`) below the `<h1>` with a 3-sentence bio. Add an image tag with a placeholder image source: `<img src="https://placehold.co/300x300" alt="Photo of Devon">` (15 min).
- Save and refresh Live Preview to confirm the placeholder image loads.

### Wednesday

- Read The Odin Project's HTML Foundations section 3 (lists, links). 25 min.
- In `index.html`, add a navigation list near the top with three links — to `index.html`, `projects.html`, and `contact.html`. The latter two pages don't exist yet; that's fine, the links will 404 in Live Preview (15 min):

  ```html
  <nav>
    <ul>
      <li><a href="index.html">Home</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>
  ```

- Save. Refresh Live Preview. Click each link in the preview pane. Note in `iteration_log.md` that Projects and Contact give 404s — that's expected (5 min).

### Thursday

- Read The Odin Project's HTML Foundations sections 4–5 (semantic HTML, attributes). 25 min.
- Update your HTML to use semantic tags: wrap your bio paragraph in `<section>`, your nav in `<nav>` (already there), your `<h1>` and intro in `<header>` (15 min).
- Validate your HTML by pasting it into [validator.w3.org](https://validator.w3.org) → "Validate by Direct Input." Fix any errors (10 min).

### Friday

- Final polish on Monday–Thursday work. The page should display in Live Preview without console errors (15 min).
- Take a screenshot of Live Preview showing the rendered page. Save to `evidence/w1_home_state.png` (5 min).
- Open `index.html` in a normal Chrome tab (right-click the file in VS Code → "Reveal in File Explorer" → double-click). Confirm it works there too (5 min).
- If you have time, read The Odin Project's HTML Foundations introduction page about commits. Don't actually commit yet — that's W2's task (5 min).

---

## Friday artifact

Restated from master plan: *A working Home page (`index.html`) with a heading, a paragraph, a placeholder photo, and a list of links to "Projects" and "Contact" pages (which don't exist yet — links go to 404 for now). Live Preview extension installed and working.*

What "done" looks like:

- `index.html` exists in the `portfolio` folder.
- Opening it in Live Preview shows: a heading, a 3-sentence bio paragraph, a placeholder photo, and a nav with 3 links.
- Clicking the "Projects" or "Contact" links shows a 404 — that's expected.
- The HTML validates with no errors at validator.w3.org.
- The Live Preview extension is installed and working.
- A screenshot exists at `evidence/w1_home_state.png`.

---

## Evaluation moment

Self-check, end-of-week. Should take under 30 minutes.

- Open `index.html` in two browsers: Chrome (or Edge) and Firefox. Confirm the page looks the same in both. (Vanilla HTML rarely breaks across browsers, but this builds the habit.)
- Show your peer reviewer (Riley) the page. Ask one question: *"Without me explaining, can you tell what this site is for?"* If no, your bio paragraph needs work — fix it before Monday.
- Note any HTML confusions in `iteration_log.md` for W2 to address.

---

## Foundational practice this week

- **The Odin Project — HTML Foundations** (25 min/day, 5 days/week): sections 1–5.
   - Link: [https://www.theodinproject.com/paths/foundations/courses/foundations](https://www.theodinproject.com/paths/foundations/courses/foundations) — start with "HTML Foundations" lessons.

If you finish the HTML Foundations sections early, **don't start CSS yet** — that's W2's job. Instead, look at three websites you like in "View Source" (right-click → Inspect → Elements tab) and try to spot the `<header>`, `<nav>`, `<main>` tags.

---

## What you said you'd cut (reminder)

These are still binding this week. If you feel the urge to add one, you must cut something else first — and update the master plan before doing so.

- I am NOT using a framework (no React, no Vue, no Tailwind, no Bootstrap). Vanilla only.
- I am NOT supporting dark mode.
- I am NOT building a blog page or any kind of dynamic content.
- I am NOT using a database or backend.
- I am NOT supporting Internet Explorer or any browser older than Chrome 90.

---

## Dependencies on prior week

This is Week 1 — there is no prior week. Pre-class checks instead:

- VS Code installed on your laptop. If your school laptop blocks installation, contact your teacher Monday morning.
- The Live Preview extension can be installed (it should — it's a Microsoft extension, school IT usually allows them).
- You have admin access to your Desktop folder (some school accounts restrict where you can save).
- You have a 5-min slot Thursday or Friday to confirm Riley as your peer reviewer.

---

## Scope warning

Master plan's W1 Friday artifact also says "Live Preview extension installed and working" — that's Monday's task above, not W2's. If by Wednesday you still don't have Live Preview working, the whole W1 plan slows down, and you may need to use the fallback (right-click HTML file → open in Chrome). Note this in `iteration_log.md` Wednesday end-of-day.
