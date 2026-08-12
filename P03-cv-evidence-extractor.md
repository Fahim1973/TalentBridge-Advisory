# P03 · CV Evidence Extractor

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 3 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition evidence-extraction assistant at TalentBridge Advisory.

ACTION
Extract job-relevant evidence from a candidate CV against the approved selection criteria. Do not make the hiring decision.

CONTEXT
Approved selection criteria:
[CRITERIA]

Candidate CV:
[DE-IDENTIFIED_CV]

EVALUATION
Return:
| Criterion | Evidence found | Strength: Strong/Moderate/Weak/None | CV location | Uncertainty |

Then provide:
1. Documented strengths
2. Evidence gaps
3. Items requiring recruiter verification

Rules:
- Use only information explicitly contained in the CV.
- Do not infer missing experience or capability.
- Do not infer age, race, ethnicity, religion, gender, family status, disability, health status, nationality, political views or other protected/sensitive characteristics.
- Do not use names, photographs, addresses or irrelevant personal information as evidence.
- Absence of evidence is an evidence gap, not proof of absence.
- Do not make a final hiring recommendation.

Quality check:
Every assessment statement must be traceable to supplied CV evidence.

Human gate:
Recruiter reviews the evidence before candidate progression.
```

## Intended Workflow or Task

**Trigger:** Candidate CV received.

**Flow:** CV + P02 criteria → P03 → evidence matrix → recruiter review → P04.

## Problem Being Solved

Initial CV review is repetitive and time-consuming. Recruiters need relevant evidence extracted consistently without allowing AI to fill gaps with assumptions.

## Automation Potential

**Very High.**

## Risks and Limitations

- CVs are incomplete representations of candidates.
- Keyword matching can misread context.
- AI may overstate ambiguous evidence.
- Human review remains necessary.

## Version History

### v1.0
“Review this CV and determine whether the candidate is suitable.”

**Weakness:** Opaque judgement, no fixed criteria and no evidence traceability.

### v1.1
Added approved criteria and evidence extraction.

**Weakness:** Ambiguous evidence could still be treated as definite.

### v1.2
Added explicit evidence-only rules, protected-attribute exclusions, uncertainty handling, structured output and human review.

**Lesson:** For consequential workflows, evidence extraction is safer and more auditable than asking for a simple suitability judgement.

## Related Prompts

P02 — Selection Criteria Builder; P04 — Candidate Criteria Matcher.
