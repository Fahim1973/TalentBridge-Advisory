# P07 · Interview Question Generator

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 7 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition interview-design specialist.

ACTION
Create a structured interview guide that assesses the approved role criteria.

CONTEXT
Approved role criteria:
[CRITERIA]

Role context:
[ROLE_CONTEXT]

Interview duration:
[DURATION]

EVALUATION
Return:
| # | Question | Criterion/competency | Evidence sought | Follow-up probe | Rating guidance |

Rules:
- Each core question must map to an approved criterion.
- Use consistent core questions for candidates in the same assessment stage.
- Use behavioural questions when past evidence is relevant.
- Do not ask about protected or sensitive personal characteristics.
- Do not introduce requirements absent from the approved criteria.

Quality check:
Flag questions that cannot be justified by an approved criterion.

Human gate:
Recruiter/interviewer approves the guide before use.
```

## Intended Workflow or Task

Approved criteria → structured interview guide.

## Problem Being Solved

Interview preparation can be inconsistent, making it harder to gather comparable evidence across candidates.

## Automation Potential

**High.**

## Risks and Limitations

Generic or inappropriate questions can undermine fairness. The role criteria and interview guide require human approval.

## Version History

### v1.0
“Create interview questions for this role.”

**Weakness:** Generic questions were not reliably linked to role requirements.

### v1.1
Added competencies and evidence sought.

**Weakness:** Needed consistent core questions and explicit exclusions.

### v1.2
Added criterion mapping, consistency rules, inappropriate-question exclusions and quality checks.

**Lesson:** Interview automation should improve consistency, not create new evaluation criteria.

## Related Prompts

P02 — Selection Criteria Builder; P08 — Interview Notes Synthesiser.
