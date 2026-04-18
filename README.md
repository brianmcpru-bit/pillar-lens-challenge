# Pillar Lens Build Challenge

A 72-hour public build challenge from [Pillar Client Services](https://pillarcs.co.uk).

Build a reconciliation engine for an IFA client book. The best two submissions get a founder conversation, a paid two-week contract trial, and a £120-150k OTE role if it fits. No cash prize. The prize is the role.

## Start here

1. Read the full brief: [Pillar_Lens_Build_Challenge.md](./Pillar_Lens_Build_Challenge.md)
2. Pull the synthetic dataset: [./data/](./data/)
3. Copy the manifest template: [submission_manifest.example.yaml](./submission_manifest.example.yaml)

## What you are building

Three deliverables inside 72 hours:

1. An MCP server called `pillar-lens-mcp` exposing six tools (`list_clients`, `get_client_positions`, `get_client_fees`, `estimate_cost_to_serve`, `reconcile_client`, `find_anomalies`).
2. An adviser-facing dashboard, deployed at a public HTTPS URL.
3. A `CLAUDE.md` and a skills pack that shows how you actually used Claude Code to ship this.

The full spec, the data contract, the reference cost-to-serve model and the fee resolution rule are all in the brief.

## How submissions are evaluated

Two passes.

**Quantitative (automated).** An MCP stdio client launches your server from `submission.yaml`, calls the six required tools, and diffs against private ground truth derived from the synthetic dataset. Scored out of 100 on tools present, coverage, classification accuracy, anomaly recall and soundness (monotonicity).

**Qualitative (Claude reads the repo).** Three axes at ten points each: MCP design, handoff-ability, adviser UX.

Composite = quantitative * 0.60 + qualitative-scaled * 0.40.

Top ten submissions go to the founders for video triage. Top five get installed locally. Top two get a 90-minute founder call and a paid two-week trial.

Every entrant gets their scorecard.

## How to submit

When you are ready:

1. Put your code, dashboard source, `CLAUDE.md` and skills pack in a public GitHub repo.
2. Add a `submission.yaml` at the repo root using [this template](./submission_manifest.example.yaml). Include your deployed dashboard URL and a demo video under five minutes.
3. Email [brian@pillarcs.co.uk](mailto:brian@pillarcs.co.uk) with the repo URL.

Submission window opens Monday 27 April 2026 at 09:00 BST and closes Thursday 30 April 2026 at 09:00 BST.

## Data and terms

The synthetic dataset is fictional. No real client data is involved. Use it however you like for this challenge.

Your submission remains your code. By submitting you agree we can read it, run it, score it and show internal stakeholders. If you rank in the top two we will have a separate conversation about ongoing rights before any contract is signed.

We do not share your submission, your score, your contact details or your identity with other entrants or third parties.

## Who we are

Pillar Client Services is a UK financial services infrastructure business running white-label, non-advice client reviews for IFA firms. Post-pilot, revenue in, reviews delivered. Co-founders: Brian McLaughlin (25+ years UK financial services sales and distribution) and Damien Paterson (operations, also the live pilot firm).

## Questions

Open an issue on this repo, or email [brian@pillarcs.co.uk](mailto:brian@pillarcs.co.uk).

---

Take care,
Brian
