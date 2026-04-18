# Pillar Lens Build Challenge

Build the hardest single thing Pillar CS needs. The best two builders get a real conversation about a full-time role. No cash. No gimmicks. The work speaks.

---

## Who we are

Pillar Client Services is a UK financial services infrastructure business. We run client reviews for Independent Financial Adviser firms, under their brand, for clients they cannot profitably service themselves. Zero regulated advice. Flat fee per review. Target £2M EBITDA in 24 months, no external capital.

Built by Brian McLaughlin (co-founder, 25+ years UK financial services sales) and Damien Paterson (co-founder, operations, also the live pilot firm). We run a live pilot at Paterson Financial Planning. Reviews completed. Revenue in from real escalations. Dashboard is working. The business is real.

What we need now is a builder who can work inside Claude Code and Cowork and turn our domain into working software faster than anyone else we can hire.

## Why this exists

The market offers us rooms full of generalist engineers who will learn our domain slowly, write framework code no one owns, and leave after 18 months. We do not want that.

We want one person. Someone who already ships with Claude Code. Someone who writes MCP servers for breakfast. Someone who understands that good software in a regulated industry is about getting the data reconciled and the edges right, not about adding features.

A public scraper will surface some of you. The ones who ship in the open. But the best candidate might be quietly building inside a regulated firm and cannot post what they do. This challenge is how we reach that person.

---

## The brief: Pillar Lens

**What it is.** A reconciliation engine for an IFA's client book. Given the adviser's back-office data (Intelliflo is the dominant platform, we will provide a synthetic export), produce a reconciled per-client view showing AUM, annual fee revenue, cost-to-serve estimate, and profitability. Then surface a ranked list of clients who cost more to service than they generate, which is Pillar's target segment.

**Why it matters commercially.** Every IFA principal we speak to says "we have too many small clients and we cannot easily see who they are." Nobody has a single screen that answers the question. This single artefact is the opening move of every Pillar sales conversation. Get it working and Pillar's enterprise value steps up immediately.

**Why it is hard.** Back-office data is messy. Fees are stored in four different fields depending on the product wrapper. Some clients have joint wrappers that need to be aggregated. Cost-to-serve is implied, not stored. Household groupings are inconsistent. You cannot trust a single field.

**Why it is a good test.** A working Pillar Lens touches every Claude skill we care about:
- MCP server design (data access)
- Claude Code as a build environment (skills, plugins, CLAUDE.md discipline)
- Agentic reconciliation (using Claude to resolve ambiguity in fields)
- Clean UI (adviser-facing dashboard, not a developer toy)
- Audit trail (regulated industry, every number needs a source)

---

## What you are building

Ship three artefacts, in this order of importance:

### 1. An MCP server called `pillar-lens-mcp`

A Python or TypeScript MCP server exposing these tools at minimum:

- `list_clients(firm_id)` — returns client IDs, household groupings, joint-holder links
- `get_client_positions(client_id)` — returns all wrappers (ISA, SIPP, GIA, pension, bond) with current value and inception date
- `get_client_fees(client_id, period="12m")` — returns annualised fees actually paid, source-tagged by field
- `estimate_cost_to_serve(client_id)` — a configurable function that takes a firm's inputs (RM time per review, review frequency, platform cost, oversight overhead) and produces an annual £ cost
- `reconcile_client(client_id)` — aggregates the four above into one record with provenance for every figure

Bonus if you add `find_anomalies(firm_id)` — heuristic surface of clients where fee data looks wrong (nil fees on a £200k pot, or six-figure fees on nothing at all, for example).

### 2. An adviser-facing dashboard

Any tech stack you like. Must:
- Render the ranked list of clients by profitability (£ revenue minus £ cost-to-serve)
- Let the user set the cost-to-serve assumptions at the firm level (RM hourly rate, review hours per client per year, platform fee, overhead %)
- Show provenance on hover for every number (which field from which system, when it was last updated)
- Have a clear export of "sub-profitable client list" to CSV

### 3. A `CLAUDE.md` + skills pack

Show how you would keep a Claude Code agent productive in this codebase. Include:
- The `CLAUDE.md` at repo root, as if the next engineer was joining tomorrow
- At least one `.claude/skills/` module you would use daily (examples: reconciliation debug, fee-data quality check, adviser onboarding)
- Short written rationale for the architecture choices

---

## Synthetic data we provide

We publish a synthetic Intelliflo-style export when the challenge opens. 501 synthetic clients, 896 positions, 895 fees. Five deliberate broken records documented in `schema.md`. No real PII, all emails `.invalid`, all names synthetic.

Schema mirrors what Intelliflo exposes. If you have experience with Intelliflo's real API, ignore anything you know from that source. Work only from the synthetic export. We are not testing whether you can reverse-engineer Intelliflo. We are testing whether you can reason cleanly from messy data.

### Reference assumptions (use these or beat them)

You do not have to match these numbers. You do have to handle the ambiguity they describe. Document your choice in the README.

**Cost-to-serve reference model.** £540 baseline per client per year, plus £120 per extra wrapper beyond the first, plus £90 if the client has a joint holder, plus £150 if the client is flagged gone-away. Pick your own model if you prefer, but justify it.

**Fee resolution reference rule.** Prefer `ongoing_adviser_charge_gbp` when non-null and greater than zero. Otherwise derive from `ongoing_adviser_charge_pct` times total positions value. `initial_adviser_charge_gbp` is a one-off and must be excluded from the ongoing figure. Again, override if you prefer, but document your rule.

The evaluator does not require your numbers to match ours. It checks whether the classification (sub-profitable yes or no) matches ground truth and whether soundness properties hold (net = fee minus cost; cost rises with position count).

---

## Evaluation

Two passes. One automated. One human-plus-Claude.

### Pass 1 — quantitative, automated

Every submission is scored by an MCP stdio client that launches your server from the manifest you ship. It calls your six required tools and diffs the output against a private ground-truth file. Scored out of 100:

- Tools present (10): server exposes all six required tools
- Coverage (25): reconciles every non-broken client in the dataset
- Classification accuracy (25): `sub_profitable` flag matches ground truth on a sampled 80-client cohort
- Anomaly recall (25): `find_anomalies` surfaces the five deliberate broken records
- Monotonicity (15): net profit equals fee minus cost within 1% tolerance, and cost rises with position count

### Pass 2 — qualitative, Claude-read plus human

Any submission scoring 60 or above on Pass 1 goes through Claude against a three-axis rubric, each out of 10:

- MCP design: adviser-friendly tool names, shaped outputs, actionable errors
- Handoff-ability: could a Pillar engineer ship this on day one
- Adviser UX: does the dashboard make sub-profitable obvious in three seconds

### Composite

```
Final score = (quantitative / 100) * 60 + (qualitative / 30) * 40
```

Top 10 to Brian for video triage. Top 5 installed and run locally. Top 2 into a founders conversation.

Scoring is reproducible. Every entrant who asks gets their full scorecard after selection closes. No black-box decisions.

---

## Timeline

- **Kickoff:** challenge opens Monday 20 April 2026, 09:00 BST. Submissions close Thursday 23 April 2026, 09:00 BST.
- **Clarifications window:** 48 hours after kickoff, open Q&A thread in GitHub Discussions on the challenge repo
- **Deadline:** 72 hours after kickoff, 23:59 UK time
- **Review:** 5 working days
- **Announcement:** top two shortlisted publicly (with consent), scoring sheets published, conversations scheduled

If you have never looked at an IFA back-office before, 72 hours is tight. That is deliberate. We are looking for builders who can work with incomplete context and ship anyway.

---

## How to submit

1. Public GitHub repo containing code, dashboard, `CLAUDE.md`, skills pack, and a README.
2. A `submission.yaml` at the repo root. Template published in the challenge repo. This is how our evaluator launches your MCP server. No manifest, no score.
3. A deployed adviser dashboard URL (Vercel, Netlify, Fly, Railway — anywhere that will respond to HTTPS GET for the evaluator period). Local-only dashboards do not count.
4. A demo video under 5 minutes (Loom, YouTube unlisted, Vimeo). Walk through one adviser task. Show how the dashboard surfaces it. Show what your MCP did.
5. Email the repo URL, dashboard URL, and video link to **brian@pillarcs.co.uk** with subject line "Pillar Lens Challenge — [your GitHub handle]"

No need for a CV. Your GitHub is your CV.

---

## What you get

- **Shortlisted two:** a 90-minute conversation with Brian and Damien. If it fits, we move to a paid two-week contract trial. If the trial fits, we discuss a full-time Lead Engineer role, £120k to £150k OTE depending on experience and equity structure, Scotland or remote-UK. We prefer Scotland, we can live with remote-UK.
- **Shortlisted but not taken forward:** published case study of your work with your permission, LinkedIn recommendation from Brian, introductions to the other IFA firms in our pipeline if useful. Pillar will not use your code in production without a licensing conversation.
- **Everyone else:** the synthetic dataset and the brief remain yours to use however you like. We hope you ship something off the back of it.

No cash prize. The prize is the role or the body of work, not a cheque.

---

## Rules

- You may use any LLM, library, or tool you like, including Claude, ChatGPT, Cursor, Copilot, Windsurf, anything else. We care about the output, not the process.
- You must disclose material use of AI in your README. This is not a gotcha. We are Claude users ourselves. We want to see how you think about division of labour between you and the model.
- You keep the IP until we contract with you. Until we both sign something, nothing of yours becomes Pillar's.
- Synthetic data is yours to use for portfolio work. Attribute Pillar if you publish.
- No submission after the 72-hour deadline. No extensions. If your life gets in the way, take it on next time.

---

## Frequently asked

**Can I team up?** Yes, pairs welcome. Submit under one handle, name both in README. Shortlist conversation includes both.

**Do I need to be in the UK?** No. Scotland preferred, UK strong, anywhere welcome. We will not sponsor a visa, but remote-UK from abroad is possible depending on tax position.

**What stack?** Your call. Python + FastAPI + React is easy. TypeScript + Next.js works. Rust if you want to. We judge the output, not the stack.

**Can I use real Intelliflo data?** No. Do not pull from a real firm's live data for this challenge even if you have access. Use the synthetic export we provide.

**Is this a free consulting gig in disguise?** No. We will not use your code in production without a paid licensing arrangement. Published case studies require your written consent.

**What if my submission is rough but my ideas are strong?** Ship it anyway with a README that explains what you would have built with more time. A thinking builder beats a polished wrapper.

---

## Contact

Brian McLaughlin  
brian@pillarcs.co.uk  
pillarcs.co.uk

Take care, B
