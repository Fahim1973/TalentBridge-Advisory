# P02 · Selection Criteria Builder

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 2 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition consultant responsible for turning an approved client brief into a consistent candidate assessment framework.

ACTION
Create measurable selection criteria that recruiters can apply consistently to every candidate.

CONTEXT
Approved structured role brief:
[ROLE_BRIEF]

EVALUATION
Produce:
| Criterion ID | Criterion | Essential/Desirable | Evidence expected | Assessment method | Weight | Notes |

Then provide:
- scoring scale;
- criteria requiring client confirmation;
- vague or difficult-to-assess criteria;
- fairness/relevance flags.

Rules:
- Use only approved role requirements.
- Do not introduce new criteria.
- Do not use protected or sensitive characteristics.
- Any suggested weight not supplied by the client must be labelled PROPOSED.
- Criteria must be relevant to the role and capable of being evidenced.

Human gate:
Recruiter and client approve the criteria before candidate comparison begins.
```

## Intended Workflow or Task

**Trigger:** P01 has been validated.

**Flow:** P01 output → P02 → approved selection framework → P03/P04.

## Problem Being Solved

Narrative job requirements can be interpreted differently by different recruiters. A structured criteria framework improves consistency.

## Automation Potential

**High.**

## Risks and Limitations

- Poor client requirements will produce poor criteria.
- Proposed weights may be mistaken for approved weights.
- Criteria can create unfair outcomes if they are not job-relevant.
- Human approval is required.

## Version History

### v1.0
“Create selection criteria for this role.”

**Weakness:** Criteria were vague and mixed essential/desirable requirements.

### v1.1
Added structured table and essential/desirable distinction.

**Weakness:** Evidence expectations and weighting were unclear.

### v1.2
Added evidence standards, proposed-weight labelling, relevance checks and client approval.

**Lesson:** Evaluation criteria must be explicit before they are used for candidate comparison.

## Related Prompts

P01 — Job Brief Structurer; P03 — CV Evidence Extractor.
