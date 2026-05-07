# Customisation

The framework is general; the defaults aren't. Adapt to your context.

## What ships as default (and where it's calibrated)

| Aspect | Default calibration | Where to change |
|---|---|---|
| Career stage | Junior / new-grad | `config.yaml` `career.stage` + `memory/feedback.md` |
| Target market | UK AI startups | `config.yaml` `career.target_markets` + `memory/project.md` |
| Visa context | UK Graduate Visa | `config.yaml` `visa.*` + Phase 4 form-question logic in `skills/job-hunt/SKILL.md` |
| CV length | 1 page | `config.yaml` `cv_format.pages` |
| CV style | ATS-friendly LaTeX, no tables/images | `cv_master.tex` (your file) |
| Cover letter length | 250–400 words | `templates/cover_letter.template.md` |
| LinkedIn DM length | ≤60 words | `templates/linkedin_dm.template.md` |
| Build engine | Tectonic | `build.sh` + `config.yaml` `cv_format.engine` |

## Common customisation scenarios

### Scenario A: I'm targeting US tech, not UK

1. `config.yaml`:
   ```yaml
   career.target_markets: ["US"]
   visa.status: opt   # or h1b / tn / citizen / etc.
   visa.description: "US OPT eligible through Aug 2026 (STEM extension); H1B sponsorship needed thereafter"
   visa.may_need_future_sponsorship: true
   cv_format.pages: 1   # or 2 — US tolerates 2 for non-junior
   ```
2. Edit `memory/project.md`: change `target_roles` and the "How LLM should treat this" paragraph to mention US-specific role titles (e.g., APM at <US-companies>).
3. Phase 1 research will now pull from levels.fyi / Glassdoor US / RepVue US instead of UK boards. Check the JDs you paste in Phase 2 mention US visa types (look for "OPT", "H1B sponsorship") and adjust your visa response per the JD's actual ask.

### Scenario B: I'm a senior IC pivoting to AI from another industry

The default skill assumes "junior with no real internship". Senior IC pivoters have different signals:

1. `config.yaml`:
   ```yaml
   career.stage: senior   # or career-changer
   ```
2. Edit `memory/feedback.md` to remove or invert junior-specific rules:
   - **Drop rule 6's "Skills before Education"** — at senior level, Experience is usually first.
   - **Add a rule**: "Lead with most recent senior IC role at recognisable employer; relegate degrees to one-line mentions."
3. Edit `cv_master.tex` to change section order: About → Experience → Projects → Skills → Education.
4. Cover letter angle: lead with "I led X for Y years at <employer>; here's what transfers to AI startups". The default "I shipped a side project" angle reads junior — replace it.

### Scenario C: I'm targeting consulting (not AI startups)

Consulting CVs follow specific conventions (case-team narratives, framework familiarity):

1. `config.yaml`:
   ```yaml
   career.industry: consulting
   ```
2. Edit `templates/cover_letter.template.md` to use consulting tone: cite a public McKinsey/BCG report, reference the firm's recent practice expansion, frame your projects as "client engagements" where applicable.
3. Cover letter length: consulting often expects 400–600 words (longer than tech). Edit the hard rule.
4. Replace `experience-bank/example-project.md` framings with consulting-relevant lenses: project size ($), stakeholder count, "framework applied" (PEST / SWOT / Porter — even if generic, consultancies expect to see them).

### Scenario D: Academic CV (not industry resume)

This is the biggest deviation:

1. `config.yaml`:
   ```yaml
   cv_format.pages: 999   # i.e. multi-page allowed
   career.industry: academic
   ```
2. Edit `cv_master.tex.example` to academic CV structure: Education → Publications → Talks → Teaching → Awards → Service. Drop Projects unless they map to publications.
3. Phase 6 outreach is largely irrelevant; academic hiring goes through formal applications + advisor networks.
4. The skill's value is lower for academia; this framework is best for industry.

### Scenario E: I want Word output instead of LaTeX

Many people prefer Word / Google Docs:

1. Convert `cv_master.tex` to `cv_master.md` (Markdown).
2. Edit `build.sh`:
   ```bash
   pandoc cv_master.md -o cv_master.docx --reference-doc=reference.docx
   ```
3. You'll lose LaTeX-level typography control. Most ATS systems accept .docx natively, sometimes prefer it.

### Scenario F: I have multiple languages of CV (English + native)

1. Add a second master file: `cv_master.tex` (English) + `cv_master_zh.tex` (Chinese, etc.)
2. Add a `language` parameter to your `config.yaml` and edit `cv-tailor` skill to pick the right master based on JD locale.
3. Maintain experience-bank in both languages — translation is non-trivial; don't auto-translate.

## What you SHOULDN'T customise

- **Hard rule 1: Never auto-submit.** This is non-negotiable. Even if you trust the skill, the Submit button stays manual.
- **Hard rule 2: Never invent metrics.** Even if it would be more impressive. Interviews probe.
- **Phase order.** Phase 3 (Review) must always come between Phase 2 (Tailor) and Phase 4 (Submit). Skipping leads to garbage submissions.
- **Tracker as source of truth.** Don't try to live without `_tracker.md`. After 10 applications you'll forget what's where.

## Adding your own rules to `memory/feedback.md`

Every time you give the skill review feedback during Phase 3, Phase 7 should add a rule to `memory/feedback.md`. Over time this file becomes **YOUR specific writing rules** — possibly the most valuable artefact in the workspace.

Audit it every 5 applications:
- Remove rules that are no longer relevant (e.g. you DID build a cohort table → delete the "don't claim cohort review" rule).
- Consolidate similar rules so the file stays under 30 entries.
- If you've written a rule based on one bad experience, mark it with the date so future-you can reassess.

## Examples directory

See `docs/examples/` for sketched-out variants:
- `visa-variants.md` — UK Graduate Visa / US OPT / Canada PGWP / EU Blue Card handling
- `market-variants.md` — UK / US / EU / APAC tech startup hiring quirks
- `career-stage-variants.md` — junior / mid / senior / career-changer playbook adjustments
