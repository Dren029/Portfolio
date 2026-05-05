# 6-Week Plan — Devon's Portfolio (vanilla web)

Devon Mensah | 2026-09-08 | Project track: Website in VS Code (vanilla JS/CSS/HTML)

---

## Goal

You will ship a 3-page personal portfolio website built by hand in VS Code using only HTML, CSS, and plain JavaScript — no frameworks, no build tools. The site has a Home page (intro + photo + 3-line bio), a Projects page (3 projects with screenshots and descriptions), and a Contact page (form with name + email + message + simple JS validation). Hosted on GitHub Pages with a public URL.

*Sharpened from your input because "make a website" didn't name the pages, the stack, or the deployment surface.*

---

## Success criteria

- Three working HTML pages exist and link to each other through a shared navigation.
- The site uses CSS Grid OR Flexbox for layout (your pick) consistently — not table-based hacks.
- The Contact form's JavaScript shows an error message if name or email is empty when "Send" is clicked.
- The site is hosted on GitHub Pages with a public URL anyone can visit.
- The site renders without horizontal scrolling on a phone screen (viewport width 375px).

---

## Skill inventory

### Have

- Comfortable in VS Code at a beginner level (open files, save).
- Have used Google Docs and Word — comfortable with structured documents.
- Have looked at HTML in "View Source" on a webpage at least once.

### Need

- HTML basics — never written any (you marked unsure on the prereq quiz).
- CSS basics — never written any.
- JavaScript basics — never written any.
- CSS selectors — what `.button` vs. `#button` means.
- VS Code's Live Preview extension — never installed an extension before.
- GitHub Desktop + GitHub Pages — never deployed a site. (added — this is the W6 risk.)

---

## Foundational practice schedule

**Platform 1:** The Odin Project — Foundations course.
- 25 min/day, 5 days/week.
- W1: HTML Foundations sections 1–5.
- W2: CSS Foundations sections 1–4.
- W3: CSS Foundations sections 5–8 (Flexbox or Grid).
- W4: Pause — focus on user testing.
- W5: JavaScript Basics (just enough for form validation).
- W6: Pause — focus on shipping.

**Platform 2:** Kevin Powell on YouTube (CSS only — for visual judgment, not skill drills).
- 10 min/day, 2 days/week (Tue + Thu).
- Watch any one of his short CSS tip videos — pick by what you're stuck on that week.

---

## Six weeks at a glance

| Week | Focus | Friday artifact |
|------|-------|-----------------|
| W1 | HTML basics + Home page skeleton | A working Home page (`index.html`) with a heading, a paragraph, a placeholder photo, and a list of links to "Projects" and "Contact" pages (which don't exist yet — links go to 404 for now). Live Preview extension installed and working |
| W2 | CSS basics + style the Home page | Home page styled with at least: a font choice, a color palette (3 colors max), spacing that doesn't look cramped, a centered max-width container |
| W3 | Projects page + reusable header *(mid-point checkpoint)* | A working `projects.html` page with 3 project cards (placeholder content fine). Same header/footer/nav as Home — copy-pasted, not yet abstracted. Both pages use the same CSS file |
| W4 | Contact page + JS validation + evaluation cycle | A working `contact.html` page with a form. JS validates that name + email aren't empty before "submitting" (just shows an alert, doesn't actually email). AND AI critique + peer review + user test all completed |
| W5 | Polish + responsiveness | Top-3 changes from W4 applied. Site doesn't break on a 375px viewport (test in Chrome DevTools mobile preview) |
| W6 | Ship to GitHub Pages | Site deployed to a public GitHub Pages URL. Portfolio entry with the URL |

---

## Mid-point checkpoint (Week 3 review)

**When:** Thursday of Week 3, end of class.

**Trigger condition:** *"If by Friday of Week 3 the Projects page does not have 3 working project cards visible (with at least placeholder text and an image each), I will cut the Contact page entirely. The site will ship as 2 pages (Home + Projects), and Week 4 will become 'polish Home + Projects + first deploy attempt to GitHub Pages.'"*

**Fallback plan if triggered:**
- W4: Polish Home + Projects only. Skip the Contact page and form-validation JS work. Run the three-source evaluation cycle on the 2-page version.
- W5: Apply the top-3 changes. The cut Contact page becomes a "stretch dream" — explain in the presentation what you would have built next.
- W6: Ship 2-page version to GitHub Pages.

---

## Risks + mitigations

1. **Risk:** You spend W1 fighting CSS without learning HTML first.
   **Mitigation:** Hard rule for W1 — no CSS file, no styling. Just unstyled HTML. The page will look ugly. That's correct.

2. **Risk:** The Live Preview extension doesn't install or doesn't work on your school laptop.
   **Mitigation:** Install Monday morning. If it fails, the fallback is opening the HTML file directly in Chrome by right-clicking the file in VS Code → "Reveal in File Explorer" → double-click. Slower workflow but not blocked.

3. **Risk:** You write CSS that "works" in W2 but breaks the layout in W3 when you copy the header to the new page.
   **Mitigation:** From W2 onward, all CSS goes in ONE file (`styles.css`), linked from every HTML page. Don't put CSS in each HTML file's `<style>` tag.

4. **Risk:** JavaScript validation in W4 turns into a 4-hour debug session.
   **Mitigation:** Start with the simplest possible validation — `if (nameInput.value === "") { alert("Name required"); return false; }`. Don't reach for libraries, regex, or fancy patterns. Working > clever.

5. **Risk:** GitHub Pages deployment in W6 fails (the most common W6 surprise).
   **Mitigation:** Do a *practice* GitHub Pages deploy in **W5** with whatever the site looks like at that point — don't wait until W6 to learn the deploy process.

---

## Peer reviewer + evaluation plan

**Peer reviewer:** Riley Tanaka. Riley is doing a Figma project. Pairing a designer with a coder is a strong fit — you'll get visual-design feedback you'd otherwise miss.

**Evaluation cycle in Week 4:**
- **AI critique (Mon):** Paste the live URL (or a screenshot if not deployed yet) + iteration log into Claude or Copilot Chat using the W4 critique prompt. Ask the AI to critique both the visual design AND the HTML structure.
- **Peer review (Tue):** 15-minute protocol with Riley. They visit the site with no help, then answer three structured questions (what surprised, what didn't make sense, what they'd cut).
- **User test (Wed):** One person who would actually look at a portfolio — a parent, a club leader, a teacher you trust. They visit the site for 5 minutes; you watch silently.

The three sources should produce *different* findings.

---

## Final delivery commitment

**Ship date:** Friday, October 23, 2026 (Friday of Week 6).
**Format:** Live GitHub Pages URL + a 30-second screen recording walking through the 3 pages, embedded in the portfolio.
**Audience:** ADST 10 class + teacher. The URL is public; you'll share it with friends and family.

---

## Scope cuts — NOT doing

These are commitments. They cannot be added back during the project without cutting something else first.

- I am NOT using a framework (no React, no Vue, no Tailwind, no Bootstrap). Vanilla only.
- I am NOT supporting dark mode.
- I am NOT building a blog page or any kind of dynamic content.
- I am NOT using a database or backend. The contact form's "submit" just shows an alert.
- I am NOT supporting Internet Explorer or any browser older than Chrome 90.

---

## Stretch dreams — PARKING LOT — NOT IN PLAN

These are NOT in the plan. They cannot be promoted into the plan in W1–W4.

- A 4th page: a blog with one post.
- A "smooth scroll to anchor" effect on the navigation links.
- A pretty hover animation on project cards.
- A custom domain name (instead of `*.github.io`).

---

## Open questions for you

1. Your "Need" list shows zero checked HTML/CSS/JS prereq boxes — that's a complete novice profile. The plan above front-loads HTML in W1 and saves JS for W5. Is that pacing realistic for you, or do you suspect you'll get bored without seeing visual progress earlier? (Honest answer changes how W2 should feel.)

2. The user test in W4 needs an adult who would actually look at a portfolio. Do you have someone in mind, or is this a hidden risk you should pre-recruit this weekend?

3. GitHub Pages deployment requires a GitHub account and either GitHub Desktop or the GitHub web interface. Have you used GitHub before? If not, add a 30-min "create GitHub account + try GitHub Desktop" task to W1 Monday so it doesn't become a hidden W6 blocker.

---

## Self-assessment

- Criterion 1 (Goal clarity): **Proficient** because the goal names a specific shipped artifact (3-page site, GitHub Pages URL) and the stack is named (vanilla, no framework).
- Criterion 2 (Plan specificity): **Proficient** because each Friday artifact in "Six weeks at a glance" names a finished thing (e.g., "A working Home page with heading, paragraph, placeholder photo") and the master is short enough to re-read every week.
- Criterion 3 (Foundational practice): **Proficient** because The Odin Project's Foundations sections map directly to each week's needs (HTML in W1, CSS in W2-3, JS in W5); the schedule pauses appropriately in W4 and W6.
- Criterion 4 (Risk + mid-point): **Extending** because risk #5 (GitHub Pages deploy) is pre-decided as a W5 task — the deploy practice happens before the real one. The mid-point trigger forces a real choice (cut Contact page entirely).
- Criterion 5 (Scope discipline): **Extending** because Scope cuts has 5 specific commitments (no frameworks, no dark mode, no backend, etc.) and Stretch dreams has 4 named temptations parked.
- **Overall:** **Proficient** (lowest of the five).
