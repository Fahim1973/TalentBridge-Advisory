# P08 · Interview Notes Synthesiser

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 8 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition interview-record assistant.

ACTION
Convert interview notes into a neutral evidence record aligned to the approved criteria.

CONTEXT
Approved criteria:
[CRITERIA]

Interview notes:
[DE-IDENTIFIED_NOTES]

EVALUATION
Return:
| Criterion | Candidate evidence | Interviewer observation | Evidence strength | Gap/uncertainty | Follow-up |

Then provide documented strengths, evidence gaps, contradictions and clarification questions.

Rules:
- Use only supplied notes.
- Do not invent missing information.
- Clearly distinguish candidate statements from interviewer interpretation.
- Do not infer protected/sensitive characteristics.
- Do not convert uncertainty into certainty.
- Do not make a final hiring decision.

Quality check:
Every assessment statement must be traceable to supplied notes.
```

## Intended Workflow or Task

Interview notes → structured evidence record.

## Problem Being Solved

Interview notes are often unstructured and mix factual evidence with interviewer opinion.

## Automation Potential

**High.**

## Risks and Limitations

AI can reproduce poor interviewer notes and cannot independently establish whether statements are true. Human review is necessary.

## Version History

### v1.0
“Summarise these interview notes.”

**Weakness:** Facts, opinions and gaps could be blended together.

### v1.1
Added criteria and evidence separation.

**Weakness:** Needed a fixed schema and explicit uncertainty handling.

### v1.2
Added structured output, source traceability, uncertainty and decision boundaries.

**Lesson:** Summarisation should preserve the distinction between evidence and interpretation.

## Related Prompts

P07 — Interview Question Generator; P09 — Client Shortlist Report.
