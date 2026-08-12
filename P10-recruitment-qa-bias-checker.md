# P10 · Recruitment QA & Bias Checker

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 10 of 10  
**Prompting framework:** RACE

## Prompt Text — v1.2

```text
ROLE
You are a Talent Acquisition AI quality-assurance assistant.

ACTION
Audit a recruitment output against the approved source information and identify accuracy, evidence, privacy and fairness risks before human release.

CONTEXT
Approved source information:
[SOURCE]

Recruitment output:
[OUTPUT]

EVALUATION
Check:
A. Factual accuracy
B. Unsupported claims
C. Evidence traceability
D. Consistency with approved criteria
E. Potential discriminatory reasoning
F. Protected/sensitive attribute inference
G. Privacy/confidentiality concerns
H. Candidate/client communication risks
I. Human-review requirements

Return:
| Category | Finding | Supporting evidence | Risk: Low/Medium/High | Recommended action |

Then provide:
- PASS / REVIEW / ESCALATE
- issues requiring human review
- corrections that can safely be made
- unresolved questions

Rules:
- Do not assume the output is correct.
- Do not provide legal conclusions; flag matters for appropriate HR/legal review.
- Do not silently remove high-risk issues.
- Do not make a candidate decision.

Final control:
An authorised human reviews the audit and approves the final recruitment output.
```

## Intended Workflow or Task

Final QA check before a recruitment output is released or used for a consequential decision.

## Problem Being Solved

AI-assisted recruitment outputs can contain unsupported claims, inconsistencies, privacy issues or inappropriate reasoning. A repeatable QA gate creates an additional control.

## Automation Potential

**High.**

## Risks and Limitations

A second AI check cannot guarantee fairness or legal compliance. High-risk issues require human escalation rather than automated correction.

## Version History

### v1.0
“Check this recruitment output for errors and bias.”

**Weakness:** Too broad to produce a consistent audit.

### v1.1
Added defined risk categories and recommendations.

**Weakness:** The model could still imply that passing the check meant legal compliance.

### v1.2
Added source traceability, risk levels, escalation and explicit non-legal/non-decision boundaries.

**Lesson:** QA prompting should identify risks and support escalation, not claim to eliminate them.

## Related Prompts

P01–P09 — final quality gate.
