# Market variants

Hiring conventions vary a lot by market. The framework's defaults are calibrated to UK AI startups; below are the main differences in other markets.

## 🇬🇧 UK AI startups (default)

- **CV length:** strict 1 page for grad / junior. 2 pages acceptable for senior IC, never 3.
- **Cover letter:** 250–400 words; expected for most roles.
- **Hiring decision-makers:** founder + small team for early stage; in-house recruiter + hiring manager for Series B+.
- **Common ATS:** Ashby, Greenhouse, Lever, Workable.
- **Salary disclosure:** mostly NOT in JD (unlike US states with pay transparency law). Glassdoor / levels.fyi triangulation is your tool.
- **Visa flag:** UK Graduate Visa is friendly; some senior roles request "no sponsorship now or in the future".

## 🇺🇸 US tech (Big Tech & startups)

- **CV length:** 1 page for new grads, 1–2 pages for mid, 2 pages OK for senior IC. Multi-page common for academic / research scientists.
- **Cover letter:** OPTIONAL at most US tech companies — many candidates skip them entirely. If you write one, keep it 200–350 words.
- **Hiring decision-makers:** in-house recruiter funnels heavily; hiring committees common at FAANG.
- **Common ATS:** Greenhouse (very common), Lever, Workday (legacy big-tech), Ashby.
- **Salary disclosure:** mandatory in CA, NY, WA, IL, CO; voluntary elsewhere. Levels.fyi is the gold standard.
- **Visa flag:** OPT friendly for international students; H1B sponsorship has been tightening since 2023. Filter for "willing to sponsor" or "no sponsorship required".
- **Tone:** more "I built X that did Y" (results-oriented), less "I want to learn" (process-oriented).

## 🇪🇺 EU (Berlin, Amsterdam, Paris, Stockholm, Dublin)

- **CV length:** 1–2 pages standard. Photo on CV common in DE / FR (but not required); rare in UK / NL.
- **Cover letter:** Often expected, especially DE / FR. 300–500 words.
- **Common ATS:** Greenhouse, Lever, Workable, Personio (popular in DE).
- **Salary disclosure:** EU Pay Transparency Directive (2026) requires disclosure for new postings — adoption rolling out.
- **Visa flag:** EU Blue Card friendly; non-EU citizens need it. Brexit shifted UK→EU mobility — UK citizens now need national work permits.
- **Tone:** more formal than UK / US — "Dear Mr/Ms Surname" still common in DE / FR.

## 🇨🇦 Canadian tech (Toronto, Vancouver, Montreal)

- **CV length:** 1–2 pages standard.
- **Cover letter:** Variable; expected for "professional" roles, optional for tech.
- **Common ATS:** Greenhouse, Lever, BambooHR.
- **Salary disclosure:** Ontario passed pay transparency 2024; rest catching up.
- **Visa flag:** PGWP very friendly. PR via Express Entry is the standard path; not employer-dependent like H1B.
- **Tone:** US-flavoured, slightly more conservative than US-tech.

## 🇸🇬 Singapore tech / fintech

- **CV length:** 2 pages common, even for junior. Templates often include date of birth, nationality (legal in SG; do not include for UK / US applications).
- **Cover letter:** Usually expected. 300–400 words.
- **Common ATS:** mix of Greenhouse, Workday, plus local ATS like JobStreet.
- **Salary disclosure:** Not required; range expected during recruiter screening.
- **Visa flag:** EP / S Pass employer-sponsored. Tighter Compass framework since 2023.
- **Tone:** more deferential / formal than US.

## 🇦🇺 / 🇳🇿 Australian / New Zealand tech

- **CV length:** 2–3 pages OK; "Australian-style CV" is more detailed than UK/US resume.
- **Cover letter:** Expected for most roles.
- **Common ATS:** SEEK, LinkedIn, Greenhouse for tech.
- **Visa flag:** AEWV (NZ) and 482/186 (AU) are employer-nominated; favoured for tech roles.
- **Tone:** UK-flavoured but more egalitarian / less formal.

## 🇮🇳 / 🇨🇳 / 🇯🇵 (Asian markets — overview only)

These differ enough from "Western" conventions that you should consult locally rather than rely on this framework's defaults:

- **🇮🇳 India:** 2-page CV norm; many tech firms use HirePro / Naukri. Junior salaries below US/UK absolute but cost-of-living adjusts.
- **🇨🇳 China:** "履历书" (lǚlì shū) often 1-2 pages; photo and ID details expected; major boards are 智联 (Zhilian), 拉勾 (Lagou for tech), BOSS 直聘. Foreign company HQs in mainland often follow Western conventions.
- **🇯🇵 Japan:** "rireki-sho" (formal CV) and "shokumu-keirekisho" (work experience CV) are separate documents. Hand-written rireki-sho still occasionally requested. Convention is heavy; framework's defaults won't fit.

## How to switch markets in this skill

1. `config.yaml`:
   ```yaml
   career.target_markets: ["US"]   # or whatever
   visa.status: opt
   visa.description: "US OPT eligible through Aug 2026..."
   cv_format.pages: 2   # if applicable
   ```

2. `memory/project.md`: update target_roles and the "How LLM should treat this" line to reference market-specific role titles and companies.

3. `memory/feedback.md`: review rules — some are UK-specific (e.g., "1 page strict") and may need adjustment.

4. `templates/cover_letter.template.md`: adjust length / formality per market norms.

5. `skills/job-hunt/SKILL.md` Phase 4 visa-question logic: replace UK examples with your target market's patterns. (PR welcome to add a `phase-4-visa-handlers/` subdirectory with per-market modules.)
