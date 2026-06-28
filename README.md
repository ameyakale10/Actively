# Actively

**A job-search command center you run with Claude Code.**

Actively turns a job hunt into a tracked, data-driven pipeline: a clean visual board of every role, an honest fit score for each, the key people to contact, your warm intros, ready-to-send outreach, and a learning loop that tells you what's working over time.

It's built to be driven by an AI agent (Claude Code) that searches for roles, tailors your resume, fills applications, finds contacts, and keeps the board up to date — while you stay in control of every send and submit.

---

## What's in here

- **`job-tracker.template.html`** — the heart of Actively: a single, self-contained HTML board (no build step, no server). Open it in any browser. Features:
  - **Four columns** — To do · Applied · Next round · Rejected — with **drag-and-drop** to move roles
  - **Sort & filter** — by fit score, date posted, or company; live text filter
  - **Per-role detail** (click a card) in tidy tabs:
    - **Overview** — summary, why it fits, and a 5-criterion **fit score**
    - **People** — your 1st-degree **warm intros** + researched **key people** (2 product + 3 talent)
    - **Outreach** — a tailored **email** (with a low-friction "reply 1/2/3" close) and a **referral message**, both copy-to-clipboard
  - **Insights panel** — funnel, response rate, avg time-to-response, outreach coverage, and a running **learnings** log
  - **Apple-style glassmorphism** UI

Everything is plain HTML/CSS/JS in one file. Edit the `ROLES`, `KP` (key people), `CONN` (your connections), `OUTCOMES`, and `LEARNINGS` arrays near the top of the `<script>` to make it yours.

## Requirements

- **A browser** — to use the tracker by itself, that's all you need.
- **[Claude Code](https://claude.com/claude-code)** — to get the AI-driven workflow (search, tailor, apply, find contacts, auto-update the board).
- **[Proficiently plugin](https://github.com/proficientlyjobs/proficiently-claude-skills)** (recommended) — the job-search / resume-tailoring / apply skills Actively builds on. Install it in Claude Code as a plugin.
- *(Optional)* **Apollo** + **Gmail** connectors for verified contact emails and outreach drafts.

## Setup

```bash
git clone https://github.com/<you>/Actively.git
cd Actively
cp job-tracker.template.html job-tracker.html   # your private working copy (gitignored)
open job-tracker.html                           # or just double-click it
```

**Use it standalone:** edit the `ROLES`, `KP` (key people), and `CONN` (your connections) arrays near the top of the `<script>` in `job-tracker.html`. No build step.

**Use it with Claude Code (the real power):**
1. Open this folder in Claude Code. It reads [`CLAUDE.md`](./CLAUDE.md) — the agent operating guide — and learns how to run Actively.
2. Install the Proficiently plugin and run `/proficiently:setup` (resume, preferences, work-history).
3. Ask Claude to *"find roles and update my Actively tracker."* It searches, scores fit, researches key people, cross-references your LinkedIn connections for warm intros, drafts outreach, and updates `job-tracker.html`.
4. You review, then do every send and submit yourself.

See [`CLAUDE.md`](./CLAUDE.md) for the full data model and conventions, so you (or your agent) can populate the board correctly.

As your status changes, drag cards between columns — it's remembered in your browser.

## How it's meant to be used (with Claude Code)

Actively shines when an agent maintains it for you. A typical loop:

1. **Search** for roles matching your targets → score and add them to the board.
2. **Tailor** your resume per role and **fill** the application (you do the final submit).
3. **Find people** — research key product/talent contacts; cross-reference your LinkedIn connections for warm intros.
4. **Reach out** — copy the tailored email / referral message.
5. **Track & learn** — move cards as you hear back; log a dated learning after each outcome so patterns surface.

## Privacy

Actively is a *template + tool*. **Your data stays yours and local.** This repo ships only example/placeholder roles and people. The `.gitignore` is set up to keep real data — your resume, contacts CSV, application history — out of version control. Never commit other people's contact data (e.g. a LinkedIn connections export).

---

## Credits & license

Actively builds on the workflow ideas of **[Proficiently](https://proficiently.com)** — an open-source (MIT) Claude Code plugin for AI-powered job search, resume tailoring, and cover letters ([github.com/proficientlyjobs/proficiently-claude-skills](https://github.com/proficientlyjobs/proficiently-claude-skills)). Big thanks to the Proficiently team. The tracker, fit-scoring layout, key-people / warm-intro system, outreach templates, and learning loop in this repo are original additions.

Licensed under the **MIT License** — see [`LICENSE`](./LICENSE). You're free to use, modify, and share it; please keep the attribution.
