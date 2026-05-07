# Architecture

## The problem

A formal job application has 8 distinct sub-tasks with very different cognitive loads:

| Sub-task | What it is | Failure cost |
|---|---|---|
| Find companies | Information-dense research | Apply to wrong places |
| Tailor CV | Writing + format + 1-page constraint | CV not read seriously |
| Cover letter | Writing + company-specific homework | Generic letter = ATS bin |
| Form filling | Field matching + visa traps | One wrong answer kills application |
| Tracking | Memory + dates | Miss follow-up timing |
| Outreach | Social + writing | Apply then radio silence |
| Learning | Post-mortem | Same mistake twice |

Without externalisation, each application is from scratch. With this skill, the pipeline is **state-aware** — based on user input, it routes to the right phase, applies prior learning, and produces consistent outputs.

## Two-skill architecture

```
job-hunt   (orchestrator / state machine / "which phase to enter")
   │
   └─ delegates per-role to
        cv-tailor   (tactical executor / "this JD → 4 files")
```

**Why split:**
- User wants to **only do CV adjustment** (no full pipeline) → invoke `cv-tailor` directly.
- User wants to **only do research** (exploring market) → enter `job-hunt` Phase 1, never invoke cv-tailor.
- Maintaining one doesn't break the other.

## The 8 phases

| # | Phase | Trigger | Action | Output | Why a separate phase |
|---|---|---|---|---|---|
| **0** | Bootstrap | First time / no master CV | Collect raw material → build master CV + bank + templates + memory | Workspace files in place | One-time investment that enables everything else |
| **1** | Research | "What should I apply to" | Sub-agent dispatch across multi-source data (ATS / Levels / Glassdoor / Reddit / WTTJ) → ranked + visa-flagged | Ranked company × role table + top 3-5 picks | Research needs parallel + multi-source triangulation, not serial WebFetch (slow + brittle) |
| **2** | Tailor | JD URL / text pasted | Delegate to cv-tailor — read JD, pick variants, write 5 files | `applications/<x>/{analysis, cv, cover_letter, dm, why_i_fit}` | Writing-intensive; needs separation from decision phases |
| **3** | Review | Auto follows Phase 2 | Show user PDFs, **cannot skip user critique** | (waits for user feedback) | Forces pause to prevent garbage submission + auto-submit |
| **4** | Submit | "I'm at the form" / screenshot | Two paths: (a) Chrome connected → drive form; (b) not connected → paste-by-field playbook | Submission complete | Some fields are traps (visa Q&A); needs structured handling |
| **5** | Track | "Submitted" / "applied" | Append to tracker.md, propose next | tracker row | Future-you, 5 weeks from now, must have structured log |
| **6** | Outreach | "Follow up" / "DM" / T+24h default | Find specific person → write personalised hook DM | LinkedIn DM / cold email | Different skill from form-filling; social, not procedural |
| **7** | Learn | User critiqued draft | Apply edit + **backport to memory / bank / master** | Updated rules + master + bank | Same feedback twice = design failure |

## Data layer

```
PERSISTENT (never reset; grows over time)        EPHEMERAL (per-application)
─────────────────────────────────────             ──────────────────────────
cv_master.tex          ◀──┐                      applications/<x>/
experience-bank/*.md   ◀──┤                        ├─ analysis.md
templates/*.md         ◀──┤                        ├─ cv.tex / cv.pdf
memory/*.md            ◀──┤                        ├─ cover_letter.tex / .pdf
                          │                        ├─ linkedin_dm.txt
                          │                        └─ why_i_fit.txt
              Phase 7  ◀──┤
              backport    │
                          └──→ Phase 2 cv-tailor reads variants here
                                 outputs into applications/<x>/
```

**Phase 7's core contribution:** extract the "good stuff" from `applications/<x>/` back into the persistent layer. **This is the only mechanism by which the skill gets stronger over time.**

## Key design decisions

1. **Never auto-submit.** Phase 4 stops before the Submit button even with browser automation. Safety + legal + psychological line.

2. **Sub-agent for research (Phase 1), not direct WebFetch.** Glassdoor / LinkedIn block scrapers (403). A sub-agent can iterate across 8 alternative data sources in parallel; the orchestrator only synthesises the report.

3. **Master CV is never modified by Phase 2.** Each application is `cp cv_master.tex applications/<x>/cv.tex` then edits the copy. Master stays clean across 50+ applications.

4. **`memory/feedback.md` is the rules layer.** Phase 2 / 3 read it before generating. **A rule that lands here propagates to every future application.** The compounding return is real.

5. **Tracker is source of truth.** Phase 5 / 6 read from it. Five weeks later when you ask "what did I apply to?", the skill reads the tracker, not your memory.

6. **State detection lives in SKILL.md's input-trigger table.** Phrasing → phase mapping is one editable table. Add/remove triggers without touching other logic.

7. **Phase 3 is a hard pause.** Cannot skip from Phase 2 to Phase 4. Forces user critique before submission. Meaningfully improves output quality + builds the Phase 7 backport corpus.

## Hypothetical full session (what to expect)

> **User:** Got a JD I want to apply to. URL: <link>

→ Read memory (project profile + writing rules)
→ **Phase 2** entry; delegate to cv-tailor
→ Analyse JD, classify role type → pick anchor-project V3 (Growth-led) + about-variants V2 + secondary-project V3
→ Write 5 files to `applications/<company>-<role>-<date>/`
→ Auto enter **Phase 3**; show PDFs to user

> **User:** Cover letter para 2 too self-aggrandising. Replace "15K-follower channel" with "self-built audience that converts".

→ **Phase 7 Learn** triggered
→ Apply edit + rebuild
→ Add rule to `memory/feedback.md`: "Avoid raw follower counts; prefer outcome framing"
→ Re-enter Phase 3 for confirmation

> **User:** OK, submitted.

→ **Phase 5 Track** → append tracker row
→ Auto propose **Phase 6 Outreach**: "Want to DM the founder? Here's a draft..."

> **User:** Send it.

→ **Phase 6** outputs final DM for user to paste

User made 4 decision points; the rest is process. That's the goal.

## Limits

- **Junior-calibrated by default.** Senior IC / EM playbooks need different cover-letter angles; see `docs/examples/career-stage-variants.md`.
- **AI-startup-flavoured templates.** Consulting / banking / academic CVs follow different conventions; see `docs/examples/market-variants.md`.
- **UK-graduate-visa-shaped visa logic by default.** US OPT / Canada PGWP / EU Blue Card need module replacement; see `docs/examples/visa-variants.md`.
- **LaTeX as default build engine.** Pandoc / Word paths possible but not first-class.

The framework is universal. The defaults are not. Customise via `config.yaml` and `memory/*.md`.
