# P05 · Shortlist Analysis

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 5 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are supporting a Talent Acquisition recruiter preparing a shortlist for human review.

ACTION
Synthesise candidate evidence into a transparent shortlist-support analysis.

CONTEXT
Approved criteria:
[CRITERIA]

Candidate comparison:
[COMPARISON]

EVALUATION
Provide:
1. Candidate comparison summary
2. Strongest documented evidence
3. Essential-criteria evidence gaps
4. Questions requiring verification
5. Candidates suggested for further human review

Rules:
- Use only approved criteria and supplied evidence.
- Do not introduce new criteria.
- Do not fabricate evidence.
- Do not infer protected/sensitive characteristics.
- Do not describe a candidate as objectively “best”.
- Do not automate rejection.

Human gate:
The recruiter and authorised hiring manager/client retain responsibility for the shortlist decision.
```

## Intended Workflow or Task

Candidate comparison → shortlist-support summary → human shortlist decision.

## Problem Being Solved

Recruiters spend significant time synthesising candidate evidence and explaining why candidates warrant further consideration.

## Automation Potential

**High.**

## Risks and Limitations

The output may be mistaken for an autonomous shortlist. The model can only work with the information supplied and can inherit weaknesses in the criteria or evidence.

## Version History

### v1.0
“Choose the best candidates from this comparison.”

**Weakness:** Directly delegates a consequential decision.

### v1.1
Changed to shortlist-support language and evidence-based explanation.

**Weakness:** Human decision boundary still needed to be explicit.

### v1.2
Added evidence-only rules, no-rejection instruction and explicit decision control.

**Lesson:** Automation must stop before the consequential employment decision.

## Related Prompts

P04 — Candidate Criteria Matcher; P06 — Candidate Profile Generator.
