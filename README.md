# TalentBridge Advisory — Talent Acquisition AI Prompt Library

## Assessment 1 | Generative AI for Business

**Business field:** Talent Acquisition / Recruitment Consultancy  
**Business:** TalentBridge Advisory  
**Solution:** AI-assisted workflow automation for recruitment operations

---

## 1. Business context

TalentBridge Advisory is a fictional mid-sized Talent Acquisition consultancy that recruits professional and specialist talent for client organisations across technology, telecommunications, finance and corporate functions.

The consultancy receives client briefs in different formats, including emails, meeting notes and documents. Recruiters then translate the brief into selection criteria, review large numbers of CVs, compare candidates, prepare shortlist profiles, coordinate interviews and produce client-facing shortlist reports.

The main operational problem is the amount of repetitive information-processing and writing required between receiving a client brief and presenting a quality shortlist to the client. The work is time-intensive, can vary between recruiters, and can create avoidable delays when vacancies are high-volume or time-sensitive.

The proposed AI solution is an assisted workflow rather than autonomous recruitment. A connected prompt library supports the repetitive processing stages, while authorised recruiters retain responsibility for validating inputs, interpreting evidence, making candidate decisions and approving client-facing outputs.

### Current recruitment workflow

```text
Client brief
    ↓
P01 — Job Brief Structurer
    ↓
P02 — Selection Criteria Builder
    ↓
Candidate CVs
    ↓
P03 — CV Evidence Extractor
    ↓
P04 — Candidate Criteria Matcher
    ↓
P05 — Shortlist Analysis
    ↓
P06 — Candidate Profile Generator
    ↓
P07 — Interview Question Generator
    ↓
P08 — Interview Notes Synthesiser
    ↓
P09 — Client Shortlist Report
    ↓
P10 — Recruitment QA & Bias Checker
    ↓
Human approval
    ↓
Client / candidate action
```

## 2. Business problems

TalentBridge Advisory's workflow has four main problems:

1. **Administrative workload:** recruiters repeatedly transform unstructured information into structured recruitment documents.
2. **Inconsistent processing:** different recruiters can interpret and summarise the same requirements differently.
3. **Shortlist preparation bottlenecks:** reviewing evidence and preparing client-ready profiles takes time, especially when applications are high volume.
4. **Risk from unstructured AI use:** unconstrained AI can introduce unsupported claims, inconsistent scoring, privacy problems or inappropriate inferences.

## 3. Proposed AI solution

The proposed solution is a **10-prompt AI workflow library** that supports repeatable recruitment tasks.

The library is designed around the principle:

> **Automate processing, not accountability.**

AI can structure information, extract evidence, draft documents and perform quality checks. It should not independently reject candidates, make final hiring decisions or release candidate information to a client.

The target operating model is:

**Human-approved input → AI-assisted processing → structured output → human verification → approved action**

---

## 4. RACE framework

The reference approach to the RACE prompting framework is **Role–Action–Context–Evaluation**. The framework is used as a consistent design pattern throughout the library.

| RACE element | How TalentBridge uses it |
|---|---|
| **Role** | Establish the professional function the AI is performing, e.g. Talent Acquisition consultant or evidence-extraction assistant. |
| **Action** | Define exactly what the AI must produce or transform. |
| **Context** | Provide the approved brief, criteria, candidate evidence, interview notes or other relevant inputs. |
| **Evaluation** | Define output structure, evidence requirements, constraints, quality checks and human-review conditions. |

The sample prompt library supplied for this assessment also identifies RACE as Role–Action–Context–Evaluation and links it to consistent, comparable outputs. This repository follows that structure. 

### Example

Instead of:

> Review this CV and tell me if the candidate is suitable.

the library uses the RACE pattern:

**Role:** You are a Talent Acquisition evidence-extraction assistant.  
**Action:** Extract job-relevant evidence against approved criteria.  
**Context:** Use the approved criteria and supplied candidate CV.  
**Evaluation:** Use a fixed table, cite evidence, flag uncertainty, prohibit unsupported inference and require human review.

---

## 5. Ten-prompt library

| ID | Prompt | Workflow problem | Automation potential |
|---|---|---|---|
| P01 | Job Brief Structurer | Unstructured client requirements | High |
| P02 | Selection Criteria Builder | Inconsistent interpretation of requirements | High |
| P03 | CV Evidence Extractor | Time-consuming initial CV review | Very High |
| P04 | Candidate Criteria Matcher | Inconsistent candidate comparison | High |
| P05 | Shortlist Analysis | Repetitive shortlist synthesis | High |
| P06 | Candidate Profile Generator | Repetitive client-profile writing | Very High |
| P07 | Interview Question Generator | Inconsistent interview preparation | High |
| P08 | Interview Notes Synthesiser | Unstructured interview documentation | High |
| P09 | Client Shortlist Report | Time-consuming client reporting | Very High |
| P10 | Recruitment QA & Bias Checker | Quality, privacy and fairness risks | High |

---

## 6. Responsible-use boundary

The prompts are decision-support tools.

They must not be used to:
- make autonomous hiring or rejection decisions;
- infer protected or sensitive candidate characteristics;
- invent candidate experience or qualifications;
- disclose unnecessary personal information;
- provide unsupported legal conclusions;
- replace authorised recruiter or hiring-manager judgement.

For assessment testing, use fictional or appropriately de-identified information.

---

## 7. Iteration evidence

Each prompt progresses from a baseline to a more controlled version.

The iteration method is:

**V1 → test → weakness identified → V2 → test → final version**

The consolidated evidence is in `prompt_library_iterations.md`. The reusable structure is in `iteration-log-template.md`.

Actual test results should be recorded from genuine runs. This repository does not present invented test scores as completed testing.

---

## 8. Repository files

- `README.md`
- `iteration-log-template.md`
- `prompt_library_iterations.md`
- `P01-job-brief-structurer.md`
- `P02-selection-criteria-builder.md`
- `P03-cv-evidence-extractor.md`
- `P04-candidate-criteria-matcher.md`
- `P05-shortlist-analysis.md`
- `P06-candidate-profile-generator.md`
- `P07-interview-question-generator.md`
- `P08-interview-notes-synthesiser.md`
- `P09-client-shortlist-report.md`
- `P10-recruitment-qa-bias-checker.md`
