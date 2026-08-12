# P01 · Job Brief Structurer

**Business:** TalentBridge Advisory  
**Current version:** v1.2  
**Workflow step:** 1 of 10  
**Prompting framework:** RACE — Role, Action, Context, Evaluation

## Prompt Text — v1.2

```text
ROLE
You are a senior Talent Acquisition consultant at TalentBridge Advisory.

ACTION
Convert the supplied client recruitment brief into a structured recruitment brief that a recruiter can validate and use for selection-criteria development.

CONTEXT
Client brief:
[CLIENT_BRIEF]

EVALUATION
Produce:
1. Role title
2. Role purpose
3. Key responsibilities
4. Essential requirements
5. Desirable requirements
6. Technical competencies
7. Behavioural competencies
8. Experience requirements
9. Location/work arrangement
10. Missing information
11. Contradictions or ambiguous requirements
12. Questions for client clarification

Rules:
- Use only the supplied client brief.
- Do not invent salary, benefits, qualifications, responsibilities or organisational facts.
- Preserve the client's meaning.
- Mark ambiguous information as UNCLEAR rather than guessing.
- Do not introduce protected or sensitive characteristics as selection criteria.
- End with a source-check confirming that requirements are traceable to the brief.

Human gate:
A recruiter must validate the structured brief before it is used for candidate assessment.
```

## Intended Workflow or Task

**Trigger:** A new client vacancy is received.

**Flow:** Client brief → P01 → structured recruitment brief → recruiter validation → P02.

## Problem Being Solved

Client requirements arrive in inconsistent formats. Recruiters spend time interpreting emails, meeting notes and documents before they can create consistent selection criteria.

## Automation Potential

**High.**

The task is repetitive and text-based, but the client brief still requires human validation where requirements are ambiguous.

## Risks and Limitations

- AI may misinterpret ambiguous client language.
- AI may introduce an unsupported requirement if constraints are weak.
- Client requirements themselves may contain inappropriate or discriminatory criteria.
- Human validation is required before candidate assessment.

## Version History

### v1.0 — Baseline
**Prompt:** “Turn this client job brief into a recruitment summary.”

**Observed weakness:** The output varied in structure and did not reliably surface missing information.

### v1.1 — RACE version
Added the Talent Acquisition role, explicit action, supplied context and structured evaluation/output requirements.

**Observed improvement:** More consistent structure, but ambiguity handling remained insufficient.

### v1.2 — Current
Added explicit non-invention rules, UNCLEAR handling, source traceability and human validation.

**Lesson:** Clear evaluation criteria and constraints are necessary for production-oriented use.

## Test Notes

Test against fictional client briefs containing clear requirements, missing fields and ambiguous language. Record actual outputs in the iteration log.

## Related Prompt

P02 — Selection Criteria Builder.
