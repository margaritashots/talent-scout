# Talent Scout

Talent Scout is a human-approved agentic sourcing system for teams that need to move fast without lowering the bar.

It helps recruiting teams turn role context into an ideal candidate profile, search approved talent sources, review inbound applicants, prioritize candidates with evidence, and draft personalized outreach for recruiter approval.

This is a public, portfolio-grade starting point: part product brief, part operating system, part prompt library, and part prototype. It is intentionally lean so a founder, recruiter, or talent partner can adapt it to their own workflow.

## Why I Built This

I built Talent Scout to explore a fundamental shift in how humans and AI hire together. Recruiting has always had a tension between speed and depth: move fast and you risk shallow matching; go deep and you run out of hours. Talent Scout is my attempt to design a system where AI handles the repetitive research, synthesis, prioritization, and drafting while humans keep ownership of judgment, candidate experience, and final decisions.

The goal is not to replace recruiters. The goal is to give strong recruiters more leverage.

## Recruiting Philosophy

- Keep humans human.
- Use AI to reduce busywork, not remove judgment.
- Prioritize evidence over vibes.
- Treat candidate experience as part of the product.
- Move fast, but keep review gates where trust matters.
- Build systems that improve as the team learns.

## What Talent Scout Does

- Builds an ideal candidate profile from role context, calibration examples, and scorecards.
- Searches approved outbound sources such as ATS rediscovery pools, LinkedIn Recruiter, GitHub, Reddit, and public communities.
- Reviews inbound applicants and routes them into clear next steps.
- Creates a recruiter review queue with fit evidence, risk signals, source context, and recommended action.
- Drafts candidate-safe outreach, nurture, and follow-up messages for human approval.
- Tracks feedback loops so sourcing quality improves over time.

## What Talent Scout Does Not Do In V1

- It does not auto-send outreach.
- It does not auto-book candidates without recruiter-approved rules.
- It does not store real candidate data in this repo.
- It does not scrape platforms or bypass platform rules.
- It does not replace recruiter judgment.

## Repo Map

- `docs/talent-scout-prototype.html` - static synthetic demo of the sourcing command center.
- `docs/product-brief.md` - product framing, audience, and operating principles.
- `docs/agentic-sourcing-workflow.md` - outbound sourcing workflow from role context to approved outreach.
- `docs/inbound-applicant-workflow.md` - inbound applicant review, routing, and candidate-safe next steps.
- `docs/connector-roadmap.md` - integration roadmap for recruiting systems and talent sources.
- `docs/prompt-spec.md` - reusable prompt patterns and structured inputs/outputs.
- `docs/review-gates-and-safety.md` - human approval gates, privacy defaults, and anti-spam principles.
- `docs/learning-loop.md` - how the agent improves through feedback and outcomes.

## Public-Safe Demo

The prototype uses synthetic roles, synthetic candidates, and fictional signals. It is designed to show the operating model without exposing private candidate data, internal hiring materials, or real ATS exports.

Open locally:

```bash
open docs/talent-scout-prototype.html
```

## Connector Roadmap

Talent Scout is designed around connector patterns rather than one fixed recruiting stack.

- `ATS`: inbound applicants, past applicants, silver medalists, referrals, previous screens, nurture pools, duplicate checks.
- `LinkedIn Recruiter`: search projects, saved candidates, profile context, and recruiter-approved InMail drafting.
- `GitHub`: public technical signals, project relevance, domain evidence, and repo activity.
- `Reddit`: public community signals and topic expertise with strict privacy expectations.
- `Email`: outreach drafts, follow-ups, candidate replies, and recruiter-approved sends.
- `Calendar`: availability windows, intro-call scheduling, and booking handoff.
- `Slack`: approval requests, sourcing updates, blockers, and hiring-team summaries.
- `Docs/Notion`: role briefs, scorecards, sourcing strategy, calibration notes, and learning history.

## Privacy Note

This repository should never contain real candidate profiles, private ATS exports, personal contact details, credentials, internal links, or sensitive hiring notes. External recruiting products and public conversations may inspire the category thinking, but the materials here are written in original Talent Scout language.
