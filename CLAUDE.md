# Actively — Agent Operating Guide

This file tells a **Claude Code** agent how to run the Actively job-search workflow for its user. When a user opens this repo in Claude Code, follow these conventions.

> The user stays in control of every **send** and **submit**. You prepare; they approve.

---

## What you maintain

`job-tracker.html` — the user's working copy of `job-tracker.template.html`. It's a single self-contained HTML board. You update the **data arrays** at the top of its `<script>` block: `ROLES`, `KP`, `CONN`, `OUTCOMES`, `LEARNINGS`, `STAGE`. Everything else (CSS, render functions) you leave alone.

After any change, the board re-renders on browser refresh.

## Prerequisites (have the user set these up)

- **Claude Code** with web/browser tools.
- **Proficiently plugin** (recommended) — provides `/proficiently:setup`, `:job-search`, `:tailor-resume`, `:cover-letter`, `:apply`. Install from https://github.com/proficientlyjobs/proficiently-claude-skills.
- The user's **resume**, **preferences**, and (optional) a **LinkedIn connections export** (`Connections.csv`). Keep all of this **local and gitignored** — never commit it.
- (Optional) **Apollo** MCP for verified contact emails; **Gmail** MCP for drafting outreach.

## Data model (in `job-tracker.html`)

```js
ROLES = [{
  status,        // "short" (To do) | "applied" | "next" | "rejected"
  company, role, pay, loc,
  tags: [..],    // short labels e.g. "AI/ML","Fintech"
  score,         // overall fit 0–100
  url, posted,   // posting link + human date ("Jun 27, 2026 · today")
  li,            // LinkedIn people-search URL for the company
  note,          // short status note shown on the card
  summary, why,  // role summary + why-it-fits-the-user
  crit: [["Role / title match",N], ...],  // the 5 fit criteria, 0–100
  email, referral // outreach email + referral DM (template literals)
}]
KP   = { "Company": { product:[[name,title,url],..2], talent:[[name,title,url],..3] } }  // use null name + title if unknown
CONN = { "Company": [[name,title,url], ..] }   // the user's 1st-degree connections at that company
OUTCOMES = { "Company": { applied:"YYYY-MM-DD", responded:"YYYY-MM-DD"|null, result:"awaiting|next|rejected" } }
STAGE = { "Company": "startup|growth|enterprise" }
LEARNINGS = [{ date, text }]
```

## Conventions

**Fit score (0–100, five criteria).** Score each role on: Role/title match · AI/agentic depth · Seniority alignment · Location fit · Comp in range. Average into `score`. Be honest — don't inflate.

**Key people (every role).** Research and fill `KP`: **2 product** people (Head/VP/CPO of Product or the likely hiring manager) + **3 talent** (recruiters / TA / people team), with name + title + LinkedIn URL via web search. If a real name can't be verified, use `null` + the title to search — never fabricate. Emails are fetched later (Apollo) at apply time, not stored here.

**Warm intros.** If the user provides a LinkedIn connections export, cross-reference it against each role's company and fill `CONN` with their 1st-degree contacts (prefer recruiters and product peers — they drive referrals). Surface these prominently; warm beats cold.

**Outreach voice.** Emails are short and human (no corporate filler, no em-dashes), tied to one concrete win. End every outreach email with a low-friction close: *"I know your inbox is full — to make this a 5-second reply, just send back a number: 1 — let's talk · 2 — not a fit · 3 — send a one-pager."* Referral DMs are 2–3 lines.

**Learning loop.** After each outcome (rejection / interview / offer), append a dated `LEARNINGS` entry: observation → hypothesis → action. The Insights panel computes the funnel, response rate, avg time-to-response, and outreach coverage. Note honestly that signal is thin below ~10–15 applications.

**Status moves.** Users drag cards between columns or use the per-card "Move to" dropdown; moves persist in their browser (localStorage). When you learn of a status change, also update `status`/`OUTCOMES` in the file so it's durable.

## Privacy (non-negotiable)

- **Never commit** the user's real `job-tracker.html`, any `*.csv` (especially a connections export — that's other people's data), resumes, or `.proficiently/` working data. The `.gitignore` already blocks these.
- Only `job-tracker.template.html` (example data) is shared. Keep it that way.
