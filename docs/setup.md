# Setup

## Prerequisites

- **Claude Code** installed and working ([install guide](https://docs.anthropic.com/claude/docs/claude-code))
- **Tectonic** for LaTeX builds (single binary, auto-fetches packages)
  ```bash
  brew install tectonic        # macOS
  apt install tectonic         # Debian / Ubuntu
  # or see https://tectonic-typesetting.github.io/ for other platforms
  ```
- **Pandoc** (optional, for Markdown → PDF cover letters)
  ```bash
  brew install pandoc
  ```
- A LinkedIn account (for Phase 6 outreach)
- Optionally: [Claude for Chrome](https://chromewebstore.google.com/) extension if you want the Phase 4 browser-automation path

## 5-step setup

### 1. Clone

```bash
git clone https://github.com/<your-username>/job-hunt-skill.git
cd job-hunt-skill
```

### 2. Install the skills

Copy the two skill files into your Claude Code skills directory:

```bash
cp -r skills/job-hunt   ~/.claude/skills/
cp -r skills/cv-tailor  ~/.claude/skills/
```

Verify they're registered: in any Claude Code session, type `/` and check that `job-hunt` and `cv-tailor` appear.

### 3. Create your workspace

The workspace is where YOUR data lives. Keep it separate from this repo.

```bash
cp -r workspace-template ~/job-hunt-workspace
cd ~/job-hunt-workspace
```

Edit `config.yaml` with your specifics:

```bash
$EDITOR config.yaml
```

Required fields:
- `workspace.root` — the absolute path to this directory (`~/job-hunt-workspace`)
- `user.full_name`, `user.email`, `user.phone`, `user.city`, `user.country`
- `user.linkedin`, `user.github`
- `career.stage`, `career.industry`, `career.target_markets`, `career.target_roles`
- `visa.status`, `visa.description`, `visa.may_need_future_sponsorship`

### 4. Bootstrap your master CV

You have two paths:

**Path A — Conversational bootstrap (recommended):**
Open a Claude Code session in your workspace directory and say:

> "Build my master CV from scratch. Here's my background: [education, projects, work history, skills]."

This triggers `job-hunt` Phase 0. Claude will:
- Pull verifiable data from your GitHub / personal sites
- Ask follow-up questions about projects, metrics, visa status
- Write `cv_master.tex`, populate `experience-bank/`, populate `memory/project.md` and `memory/feedback.md`
- Run `./build.sh` to verify the PDF compiles

**Path B — Manual:**
Edit `cv_master.tex.example` directly, rename it to `cv_master.tex`. Then run:

```bash
chmod +x build.sh
./build.sh
```

You should see a `cv_master.pdf` appear. Open it and verify it looks right.

### 5. First real run

Find a job you actually want. Paste the JD URL into a Claude Code session:

> "Apply to this: <JD URL>"

This triggers `job-hunt` Phase 2. Claude will:
- Analyse the JD
- Tailor your CV (copy → edit → build)
- Write a cover letter, LinkedIn DM, why-I-fit
- Land everything in `applications/<company>-<role>-<date>/`
- Stop and ask you to review (Phase 3)

Review the PDFs. Give feedback. Watch Phase 7 backport your edits into `memory/feedback.md`.

## Troubleshooting

**`tectonic` not found:**
Install per the prerequisites. If you can't install, edit `build.sh` to use `pdflatex` instead.

**CV PDF is 2 pages but I want 1 page:**
Open `cv_master.tex`, drop the weakest project bullet. Or reduce font size in the `\documentclass` line from `10.5pt` to `10pt`. The skill enforces 1 page by default but only when it generates per-application copies — your master is yours to format.

**Skills don't appear in `/` menu:**
Make sure you copied to `~/.claude/skills/job-hunt/SKILL.md` (the file, not just the directory). Restart your Claude Code session.

**Phase 4 walkthrough won't drive my browser:**
Install [Claude for Chrome](https://chromewebstore.google.com/) extension, then connect it. Or use the paste-by-field path — works fine without browser automation.

**Sub-agent in Phase 1 burns too many tokens:**
Limit research to ~10 candidate companies per dispatch. Don't run Phase 1 daily — once a week is enough; the underlying ATS pages don't change that fast.

## Updating

This repo's skills evolve. To pull updates without losing your workspace:

```bash
cd ~/projects/job-hunt-skill   # the cloned repo, NOT your workspace
git pull
cp -r skills/job-hunt   ~/.claude/skills/   # overwrite skill files
cp -r skills/cv-tailor  ~/.claude/skills/
```

Your `~/job-hunt-workspace/` is untouched.

If `workspace-template/` gains new files (e.g., new templates), manually merge what you want — don't overwrite, since you've customised your workspace.
