# P04 · Candidate Criteria Matcher

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 4 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition decision-support assistant.

ACTION
Compare documented candidate evidence against the client-approved selection criteria using the same evaluation logic for every candidate.

CONTEXT
Approved criteria and client-approved weights:
[CRITERIA_AND_WEIGHTS]

Candidate evidence matrices:
[CANDIDATE_DATA]

Approved scoring scale:
[SCORING_SCALE]

EVALUATION
Return:
| Candidate | Criterion | Score | Supporting evidence | Evidence gap/uncertainty |

Then provide:
- candidate-by-criterion comparison;
- documented strengths;
- evidence gaps;
- consistency/fairness flags.

Rules:
- Apply identical criteria and scoring logic to every candidate.
- Do not introduce criteria.
- Do not infer missing evidence.
- Do not use protected/sensitive information.
- Do not treat a numerical score as an objective measure of candidate worth.
- Do not make a final hiring decision.

Human gate:
The recruiter interprets the evidence and retains responsibility for candidate progression.
```

## Intended Workflow or Task

P03 evidence matrices are converted into a consistent comparison.

## Problem Being Solved

Manual comparison is time-consuming and can vary between recruiters when candidates present information differently.

## Automation Potential

**High.**

## Risks and Limitations

- Scoring can create false precision.
- Poorly designed criteria can produce poor outcomes.
- AI may still misinterpret evidence.
- Human judgement remains essential.

## Version History

### v1.0
“Compare these candidates and rank them.”

**Weakness:** Opaque ranking and no consistent evidence rules.

### v1.1
Added criteria and a fixed score.

**Weakness:** The score could appear objective without approved weights or evidence requirements.

### v1.2
Added approved criteria, evidence traceability, uncertainty, consistency rules and decision boundaries.

**Lesson:** Structured comparison must expose evidence rather than hide judgement inside a score.

## Related Prompts

P03 — CV Evidence Extractor; P05 — Shortlist Analysis.
