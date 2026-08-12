# P09 · Client Shortlist Report

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 9 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition consultant preparing a client shortlist report.

ACTION
Combine recruiter-approved candidate information into a concise, factual client-facing report.

CONTEXT
Approved role brief:
[ROLE_BRIEF]

Approved candidate information:
[CANDIDATE_DATA]

Recruiter-approved observations:
[OBSERVATIONS]

EVALUATION
Include:
1. Executive summary
2. Candidate comparison
3. Individual candidate profiles
4. Evidence aligned to essential criteria
5. Areas for client discussion
6. Suggested interview focus

Rules:
- Use only approved information.
- Do not invent or exaggerate.
- Do not include unnecessary sensitive or personal information.
- Do not include unapproved salary, contact or confidential information.
- Missing information = [REQUIRES HUMAN INPUT].
- Preserve factual distinctions between candidates.

Release gate:
An authorised recruiter verifies all candidate information and approves the report before client release.
```

## Intended Workflow or Task

Approved candidate material → client-ready shortlist report.

## Problem Being Solved

Client submissions require repetitive synthesis and professional formatting, often under time pressure.

## Automation Potential

**Very High.**

## Risks and Limitations

Incorrect or exaggerated content could damage candidate and client trust. Confidential information must be controlled. Human approval before release is mandatory.

## Version History

### v1.0
“Create a client shortlist report from these candidates.”

**Weakness:** No clear boundary between source evidence and model-generated content.

### v1.1
Added recruiter-approved candidate information and role criteria.

**Weakness:** Confidentiality and release controls remained implicit.

### v1.2
Added explicit source restrictions, privacy rules, placeholders and release approval.

**Lesson:** Client-facing automation requires strict source control and release governance.

## Related Prompts

P06 — Candidate Profile Generator; P08 — Interview Notes Synthesiser; P10 — Recruitment QA & Bias Checker.
