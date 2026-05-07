# Career-stage variants

The framework's defaults assume **junior / new-grad / first-full-time-job** seekers. Other stages need adjustment.

## Junior (default — 0–2 years post-graduation)

- **CV section order:** About → Projects → Skills → Education → Experience.
- **Anchor signal:** shipped projects, open-source contributions, distribution evidence (newsletter, channel, GitHub stars).
- **Cover letter angle:** "I built X solo, here's what transfers to your team."
- **Tone:** builder energy; bias toward portfolio over credentials.
- **What to demote:** academic specifics, internships at no-name firms, irrelevant teenage jobs.

## Mid-level (3–6 years experience)

- **CV section order:** About → Experience → Projects → Skills → Education.
- **Anchor signal:** scope at most recent role, measurable business outcomes, named team / org context.
- **Cover letter angle:** "I led X team / shipped Y product at <recognisable employer>; the relevant transferable skills are A, B, C."
- **Tone:** more measured; balance "I shipped" with "I led others to ship".
- **What to demote:** projects from before professional experience (still list, but de-emphasise).
- **What to add:** management / mentorship signal if relevant.

Adjustments to make in this skill:
- `memory/feedback.md` rule 6: change to "Experience first, not Skills first"
- `cv_master.tex.example`: reorder sections per above
- Cover letter: drop "first full-time role" framing; replace with "next chapter".

## Senior IC / Staff / Principal (7+ years experience)

- **CV section order:** About → Experience → Selected Projects (max 2-3) → Skills → Education.
- **Anchor signal:** technical depth (architecture, scale, hard problems), industry recognition (talks, publications, OSS maintainership).
- **Cover letter angle:** "I solved <hard technical problem> at <employer>; here's the relevant transfer to <company>'s stated technical priority."
- **Tone:** authoritative without arrogance; lead with the hard things you've debugged in production.
- **What to demote:** undergrad institution, early-career projects, anything with "junior" energy.
- **What to add:** OSS contributions (maintainer status > stars), public talks, technical blog posts, RFCs / design docs you've authored.

Adjustments:
- Cover letter length: 350–500 words (more permitted at senior level).
- Drop the "I want to learn" framing entirely. You're hired to teach others.
- Remove visa line if you're settled (UK ILR / US Green Card / EU permanent).
- Skill's hard rule "1 page" can flex to 2 pages.

## EM / Director (managing teams)

- **CV section order:** About → Experience → Skills (people-management + technical) → Education → Selected Projects.
- **Anchor signal:** team size led, attrition, hires made, cross-functional projects shipped.
- **Cover letter angle:** strategic leadership stories: "I rebuilt the X team during Y crisis; here's what transfers."
- **Tone:** more business-outcome-oriented than IC; talk about how you grew people, not just code.
- **What to add:** explicit team-leadership metrics (engineers led, performance reviews owned, hires landed).

Major adjustments needed:
- Most of `experience-bank/` defaults assume IC framing — re-write variants with management lens.
- Cover letter length: 400–600 words.
- This framework was not deeply designed for EM-level applications; you'll need to do more manual customisation.

## Career-changer (pivoting industries)

This is the trickiest case because you can't simply lean on past employer brand.

- **CV section order:** About (with explicit pivot story) → Selected Projects (this is where pivot evidence lives) → Skills → Experience → Education.
- **Anchor signal:** **the side projects you've shipped that prove you can do the new role** — a CV without these will not convert.
- **Cover letter angle:** "I spent X years in <prior industry> doing Y. Two years ago I started building <relevant new-industry side project>. Here's why <new industry> + my <prior expertise> is a multiplier rather than a deficit."
- **Tone:** acknowledge the pivot honestly — don't pretend you have 5 years of experience you don't have. Lean into the cross-pollination story.

Adjustments:
- `memory/project.md` "default positioning": e.g., "Senior healthcare PM pivoting to AI product roles via shipped portfolio" — be explicit about the bridge.
- `experience-bank/` should include both old-industry and new-industry projects. Skill picks based on JD.
- For each application, the cover letter does heavy lifting — invest more time in it than the CV.

Cautious note: career-change applications convert at lower rates (5-10% vs 15-20% for in-industry). Plan to send 3x more applications. The skill helps with that volume.

## "Returnship" (parental leave / care break / illness gap)

- **About paragraph:** explicitly own the gap with one sentence — don't try to hide it. "Returning to engineering after 18 months of caregiving / health recovery."
- Many companies (BCG, Goldman, etc.) have explicit returnship programs. Filter for these.
- Frame skill currency: any side project, course, OSS contribution from the gap is gold. Listing "no recent professional experience" with no countervailing signal is the failure mode.
- Cover letter: more honest about the gap than other variants. The companies that respond will not ding you for it.

## How to switch career stage in this skill

1. `config.yaml`:
   ```yaml
   career.stage: senior   # junior | mid | senior | em | career-changer | returnship
   ```

2. `memory/feedback.md`: review the 9 default rules and edit / add per your stage. Especially:
   - Rule 6 (section order) — adjust per above.
   - Rule 8 ("user is competent at self-evaluation but drifts toward founder-bio tone") — replace with your specific tone-drift to avoid.

3. `memory/project.md`: rewrite the "default positioning" line for your stage. Be specific.

4. `cv_master.tex` / `cv_master.tex.example`: reorder sections per above.

5. `experience-bank/`: re-write variants with the right framing. For senior IC, the "Engineering-led" variant should be the default; for career-changer, both old-industry and new-industry variants need to exist.

The framework is universal. The application is what you make it.
