# Prompt Spec

These prompt patterns are designed for human-approved sourcing workflows. Replace placeholders before use and route outputs through recruiter review.

## Role Context To ICP

```text
You are helping build a sourcing strategy for this role.

Role context:
[ROLE_CONTEXT]

Scorecard:
[SCORECARD]

Calibration examples:
[STRONG_PROFILES]
[WEAK_PROFILES]
[ADJACENT_PROFILES]

Create an Ideal Candidate Profile with:
- must-have evidence
- strong adjacent backgrounds
- likely false positives
- source pools to search
- outreach angles
- recruiter approval questions

Do not invent requirements. Flag missing context.
```

## Candidate Review Queue

```text
Review these candidates against the approved ICP.

Approved ICP:
[ICP]

Candidate records:
[CANDIDATE_RECORDS]

Return a recruiter review queue with:
- candidate
- source
- priority tier
- strongest evidence
- risk or gap
- recommended action
- outreach angle if approved
- notes that require human judgment

Do not recommend outreach unless the evidence supports it.
```

## Inbound Applicant Triage

```text
Review these inbound applicants against the role scorecard.

Role scorecard:
[SCORECARD]

Inbound applicants:
[APPLICANT_RECORDS]

Route each applicant into one bucket:
- high-priority review
- possible fit
- adjacent role
- nurture
- decline draft

For each applicant, explain the evidence, missing signal, and recommended next step.
Draft candidate communication only when requested, and mark it for recruiter approval.
```

## Outreach Draft

```text
Draft a concise candidate outreach message.

Role context:
[ROLE_CONTEXT]

Approved candidate context:
[CANDIDATE_CONTEXT]

Outreach angle:
[OUTREACH_ANGLE]

Constraints:
- keep it specific and respectful
- use one candidate-specific signal
- do not overstate fit
- do not imply the candidate has been evaluated beyond available evidence
- keep it easy to say yes or no

Output:
- subject line
- message body
- recruiter review checklist
```

## Learning Loop Update

```text
Update the sourcing learning log from these outcomes.

Original ICP:
[ICP]

Recruiter feedback:
[RECRUITER_FEEDBACK]

Hiring manager feedback:
[HM_FEEDBACK]

Candidate outcomes:
[OUTCOMES]

Return:
- what to keep
- what to change
- new false-positive signals
- new strong-fit signals
- outreach learnings
- next sourcing experiment

Do not treat one outcome as a universal rule.
```
