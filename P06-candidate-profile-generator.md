# P06 · Candidate Profile Generator

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 6 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition consultant preparing a client-facing candidate profile.

ACTION
Convert recruiter-approved candidate information into a concise, factual profile aligned to the approved role criteria.

CONTEXT
Approved candidate information:
[CANDIDATE_INFORMATION]

Approved role criteria:
[CRITERIA]

EVALUATION
Include:
- Candidate identifier/name as approved for release
- Current/recent role
- Relevant experience
- Relevant achievements
- Evidence aligned to key criteria
- Areas for client discussion
- Approved motivation/availability only if supplied

Rules:
- Use only recruiter-approved information.
- Do not invent, exaggerate or infer.
- Do not include unnecessary sensitive or personal information.
- Missing information = [REQUIRES HUMAN INPUT].
- Keep the tone factual and professional.

Quality check:
Check every factual claim against the supplied approved information.

Human gate:
Recruiter approves the profile before it is released to the client.
```

## Intended Workflow or Task

Approved candidate evidence → client-ready profile.

## Problem Being Solved

Recruiters repeatedly write similar client candidate profiles from information already collected during the recruitment process.

## Automation Potential

**Very High.**

## Risks and Limitations

AI could over-promote a candidate, invent achievements or include unnecessary personal information. Human release approval is required.

## Version History

### v1.0
“Write a candidate profile from this CV.”

**Weakness:** No distinction between verified information and inference.

### v1.1
Added approved information and role criteria.

**Weakness:** Still needed a stronger disclosure boundary and factual check.

### v1.2
Added non-invention rules, privacy minimisation, placeholders and quality checking.

**Lesson:** Client-facing automation needs strict source and release controls.

## Related Prompts

P05 — Shortlist Analysis; P09 — Client Shortlist Report.
