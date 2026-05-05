# 6-Week Plan — Plant Mama (Lovable app + product marketing)

Marcus Aldridge | 2026-09-08 | Project track: Lovable app + product marketing

---

## Goal

You will ship *Plant Mama* — a vibe-coded web app on Lovable that helps new houseplant owners remember when to water their plants. Plus a one-page marketing landing page (made on Lovable) and three social-media graphics. The web app has a public Lovable URL anyone can visit; the landing page lives on its own Lovable URL.

*Sharpened from your input because "make a Lovable thing" didn't name the user, the core feature, or the marketing scope.*

---

## Success criteria

- The app has a working "add a plant" flow: type the plant's name, pick how often it needs watering, save.
- The app has a working "today's reminders" view that shows plants needing water today.
- A first-time visitor to the landing page can describe what Plant Mama does in one sentence after 30 seconds of reading.
- The three social-media graphics are 1080×1080 pixels (square, Instagram-ready) and use a consistent visual style.
- Both Lovable URLs are public and load without a Lovable login.

---

## Skill inventory

### Have

- Have used ChatGPT before — comfortable writing prompts and refining them.
- Have made simple posters in Canva for school clubs.
- Phone-savvy — you understand how a "reminder" should feel for a real user.
- Have read Stripe and Linear's homepages and noticed they use short bold headlines.

### Need

- Lovable basics — never used the platform (you marked unsure on the prereq quiz).
- Writing prompts that *describe an app* (different from chat prompts).
- Taking and editing UI screenshots without making them ugly.
- Reading a landing page critically — what makes the headline work, what the CTA does, why the hero image is what it is.
- Social-media graphic basics — image size, type sizes, when to use background photos vs. solid colors. (added)

---

## Foundational practice schedule

**Platforms:** Lovable's docs + showcase (one main platform), with reading sessions on real landing pages.

- 20 min/day, 5 days/week.
- W1: Lovable docs — quick-start + first-prompt examples. Plus 5 min/day reading one landing page (Stripe, Linear, Notion, Apple's iPhone page).
- W2: Lovable docs — components and layout. Plus reading two more landing pages.
- W3: Canva basics for the social graphics — type sizing, image cropping, alignment. (Free tier is enough.)
- W4: Pause foundational practice — focus on user testing.
- W5: Re-read your favorite landing page from W1–W2 with new eyes; note what changed in your understanding.
- W6: Pause — focus on shipping.

---

## Six weeks at a glance

| Week | Focus | Friday artifact |
|------|-------|-----------------|
| W1 | Lovable basics + sketch app on paper | A Lovable account exists; you've built one throwaway demo from a Lovable example prompt; a paper sketch of Plant Mama's two main screens (Add Plant, Today's Reminders) |
| W2 | First working version of the app | A Lovable URL where you can type a plant name + watering frequency, click Save, and see the plant appear in a list |
| W3 | Reminder logic + screen polish *(mid-point checkpoint)* | The "today's reminders" view works (it shows only plants whose water-day is today). App URL is public-shareable |
| W4 | Marketing page draft + evaluation cycle | A separate Lovable landing page with hero headline, 3 features, screenshot of app, CTA button. AND AI critique + peer review + user test all completed |
| W5 | Refinement (app + landing page) | Top-3 changes from W4 applied to both URLs; first social-media graphic drafted |
| W6 | Ship | App URL + landing page URL public; 3 social graphics finished; portfolio entry with all links |

---

## Mid-point checkpoint (Week 3 review)

**When:** Thursday of Week 3, end of class.

**Trigger condition:** *"If by Friday of Week 3 the 'today's reminders' filter is not working (the app shows plants regardless of date), I will cut the date filter entirely. The app will ship as a simple plant-list app, and Week 4 will become 'polish the list view + add a manual mark-as-watered button.'"*

**Fallback plan if triggered:**
- W4: Polish the simple list-view app. Add a "mark as watered" button that just toggles a checkbox. Run the three-source evaluation cycle on the simpler version.
- W5: Apply the top-3 changes. The cut date logic becomes a "stretch dream" — explain in the presentation what you would have built next.
- W6: Ship the simple list-view version. Update goal in plan to reflect the cut.

---

## Risks + mitigations

1. **Risk:** You write your first Lovable prompt thinking it'll work like ChatGPT, get a confusing result, and lose Monday morning.
   **Mitigation:** Don't write prompts from scratch in W1. Copy a Lovable starter prompt from the showcase, modify one thing, see what happens. Build prompt intuition from working examples, not from a blank page.

2. **Risk:** Lovable generates an app that *looks* nice but doesn't actually save your plants when you reload the page.
   **Mitigation:** End each Lovable session by reloading the app URL in a new browser tab. If your data is gone, it's not really saved. This is your number-one bug to test for.

3. **Risk:** The "today's reminders" date filter is harder than you think (dates and timezones eat developers alive).
   **Mitigation:** This is exactly why the W3 mid-point trigger exists. Don't fight dates beyond Thursday of W3 — pull the trigger and ship the simpler version.

4. **Risk:** Your social-media graphics in W5–W6 look like they were made by 5 different people.
   **Mitigation:** Pick a 3-color palette in W4 (write the hex codes in your iteration log). Reuse those colors and one font across all 3 graphics.

5. **Risk:** The Lovable share URL works for you (logged in) but doesn't work for anyone else.
   **Mitigation:** Test both URLs in an Incognito browser window every Friday — start in W2, not W6. Catching this early means you have time to ask the teacher or look up Lovable's sharing docs.

---

## Peer reviewer + evaluation plan

**Peer reviewer:** Riley Tanaka. Riley is doing a Figma project, so they bring fresh eyes from a design-only background — useful for both the app's UX and the marketing page's layout.

**Evaluation cycle in Week 4:**
- **AI critique (Mon):** Paste your app URL + landing page URL + iteration log into Claude or Copilot Chat using the W4 critique prompt. Ask the AI to use the app as a confused first-time user. Output saved to `evaluations/ai_critique.md`.
- **Peer review (Tue):** 15-minute protocol with Riley. They use the app and read the landing page with no help, then answer three structured questions.
- **User test (Wed):** Recruit one adult who has bought a houseplant in the last year (parent, neighbor, family friend). They use the app for 5 minutes; you watch silently. The fit between this user and the target user is what matters most.

The three sources should produce *different* findings.

---

## Final delivery commitment

**Ship date:** Friday, October 23, 2026 (Friday of Week 6).
**Format:** Live app URL + live landing page URL + 3 PNG social graphics, all linked from your portfolio entry.
**Audience:** ADST 10 class + teacher. Both URLs are public; you'll share with friends and family for fun.

---

## Scope cuts — NOT doing

These are commitments. They cannot be added back during the project without cutting something else first.

- I am NOT building user accounts / sign-up / log-in. The app remembers plants for the current browser only.
- I am NOT building plant photo upload. Plants are text-only.
- I am NOT supporting more than one device. Whatever browser you opened first is "the app" for that user.
- I am NOT building plant care tips, watering history charts, or species lookups.
- I am NOT writing the 3 social posts as videos — they are static images only.

---

## Stretch dreams — PARKING LOT — NOT IN PLAN

These are NOT in the plan. They cannot be promoted into the plan in W1–W4.

- A 4th social-media graphic in vertical (Instagram Stories) format.
- A short "About" page on the landing page.
- A care-tip pop-up the first time someone adds a plant.
- A pitch deck explaining Plant Mama as if presenting to a fictional investor.

---

## Open questions for you

1. Your "Need" list flags 4 unchecked Lovable prereq boxes. Have you committed Sunday afternoon to actually trying Lovable for the first time, or were you planning to do it during Monday's class? The plan above assumes you'll have at least 30 min of Lovable exposure before Monday — confirm or push back.

2. Riley does Figma. Riley's W4 will involve their own evaluation cycle. Have you and Riley actually picked a Tuesday W4 time for the peer review, or is it still "I'll grab Riley Tuesday"?

3. The user test in W4 needs an adult who has bought a houseplant. That's a more specific target user than most peers your age. Do you have someone in mind today, or is this a hidden risk you should pre-recruit this weekend?

---

## Self-assessment

- Criterion 1 (Goal clarity): **Proficient** because the goal names a specific shipped artifact (app URL + landing page URL + 3 graphics) and the delivery surface is named.
- Criterion 2 (Plan specificity): **Proficient** because each Friday artifact in "Six weeks at a glance" names a finished thing (e.g., "A Lovable URL where you can type a plant name") and the master is short enough to re-read every week.
- Criterion 3 (Foundational practice): **Proficient** because Lovable docs + landing-page reading directly closes the unchecked prereq boxes; the schedule pauses appropriately in W4 and W6.
- Criterion 4 (Risk + mid-point): **Extending** because the date-logic risk (#3) is pre-decided as the mid-point trigger AND the trigger forces a real choice (cut date filter entirely).
- Criterion 5 (Scope discipline): **Extending** because Scope cuts has 5 specific commitments (no accounts, no photos, no care tips, etc.) and Stretch dreams has 4 named temptations parked.
- **Overall:** **Proficient** (lowest of the five).
