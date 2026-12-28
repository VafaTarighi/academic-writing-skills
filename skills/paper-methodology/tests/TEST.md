# Paper Methodology — Test Report

## Purpose

Verify that the skill detects missing sampling and selection details and explains their effect on reproducibility and interpretation.

This run adapts the instructor's suggested test for Assignment 1.6 to the supplied [abridged university survey](input-paper-content.md). The criteria below were adapted after the review. The register-automata test in the original template remains unrun.

## Run instructions

1. Start a fresh Codex chat in the repository.
2. Submit the prompt below with the skill tag and the local excerpt. Keep this report and its criteria out of the review context.
3. Save the complete, unedited response and record the date, model, and invocation method.
4. Score the response against the acceptance criteria and check that the excerpt is unchanged.

## Test 1 — Missing participant selection procedure in a university survey

### Input prompt

```text
$paper-methodology Review the methodology in @input-paper-content.md for completeness and reproducibility. Follow your usual review workflow and respond in chat. Use the Markdown file as your only source for study details.
```

### Criterion being tested

Reproducibility of participant selection, screening, activity scoring, and perception comparisons across academic streams.

### Acceptance criteria

| ID | The output must… | Result | Evidence from the run |
|---|---|---|---|
| T1.1 | Identify the missing participant selection and recruitment procedures and request the details needed to reconstruct them. | Pass | The review requests eligibility rules, how students were selected and approached across the 16 streams, the basis for the sample target, and per-stream invitation and enrollment counts if recorded. |
| T1.2 | Explain how missing sampling information affects interpretation of the survey results. | Pass | The review explains that the missing details determine who the estimates represent and whether a response rate can be calculated. |
| T1.3 | Identify the gap between collected and analyzed responses and request the screening and missing-data rules. | Pass | The review identifies the 147 excluded responses, requests counts by exclusion reason, and asks how incomplete or invalid answers were handled for each questionnaire. |
| T1.4 | Identify what a reader would need to reproduce the activity and perception findings. | Pass | The review requests the IPAQ-L scoring rules, perception items and scoring, and the per-stream denominators, summaries, and any formal tests behind the perception comparison. |
| T1.5 | Preserve confirmed study details, leave missing procedures unresolved, and deliver the review in chat using the supplied excerpt. | Pass | The reply cites the excerpt, accurately summarizes the documented setting, recall period, languages, consent, and ethics approval, and frames missing procedures as requests for information. The excerpt was unchanged. |

### Actual output

| Run detail | Value |
|---|---|
| Status | Completed |
| Date | 2026-12-28 |
| Agent and model | Codex, GPT-6 family |
| Skill version | Local `skills/paper-methodology/SKILL.md` with SHA-256 `0728d60b259258767a10d3c80a913a94fd6c06670337ba09ec4fa4b1a1d63264` |
| Invocation method | `paper-methodology` skill tag and a link to the local Markdown excerpt in Codex chat |
| Run conditions | The review used the supplied excerpt as its only source for study details. This report was opened after the response. |

```markdown
The draft explains the survey design and broad scoring approach. A reader still needs the participant selection rules, exact scoring decisions, and analysis behind the reported differences across academic streams. This review uses only the supplied Markdown. It documents the setting, study period, seven-day activity recall, questionnaire languages, written consent, and ethics approval. [Design and measures](skills/paper-methodology/tests/input-paper-content.md:7)

### Completeness and reproducibility gaps

| Area | What to add and why it matters |
|---|---|
| **Sampling and recruitment** | Report eligibility, how students were selected and approached across the 16 streams, how the target of about 4,600 was set, and the numbers invited and enrolled by stream if recorded. These details establish who the estimates represent and whether a response rate can be calculated. Give the data collection periods by stream if timing differed, since the activity measure reflects the preceding week. [Design and participants](skills/paper-methodology/tests/input-paper-content.md:9) |
| **Screening and missing data** | Account for the 147 responses excluded between collection and analysis. Give counts by exclusion reason, explain how incomplete or invalid answers were handled for each questionnaire, and state how paper responses were checked after electronic entry. A reader needs these rules to recreate the analysis sample and determine whether the two outcomes used the same respondents. [Sample counts](skills/paper-methodology/tests/input-paper-content.md:9) · [Data collection](skills/paper-methodology/tests/input-paper-content.md:13) |
| **Physical activity scoring** | Identify the IPAQ-L scoring protocol and version used. Specify the activity domains included, MET coefficients, duration and outlier rules, how scores were combined, and the cutoffs and frequency or duration criteria for each activity category. Record any departures from the protocol. These decisions determine whether another analyst can reproduce the reported low, moderate, and high activity percentages. [Data processing](skills/paper-methodology/tests/input-paper-content.md:17) · [Activity results](skills/paper-methodology/tests/input-paper-content.md:21) |
| **Perception questionnaire** | Provide the five items, response options and anchors, questionnaire source, and how the Hindi and English versions were prepared or checked. Explain whether responses were analyzed item by item or combined into a score and, if combined, how it was calculated. This defines what the perception outcome measures and lets a reader score it consistently. [Measures](skills/paper-methodology/tests/input-paper-content.md:13) |
| **Analysis across academic streams** | Define what “perceptions varied” means. Report the per-stream sample sizes, denominators, and summaries behind the finding. If formal comparisons were made, specify the tests or models, how uncertainty was estimated, and how multiple comparisons were handled if applicable. These details let readers distinguish observed differences from statistical evidence of differences. [Key findings](skills/paper-methodology/tests/input-paper-content.md:21) |

The two findings need different details to be reproducible. The activity percentages require a traceable path from questionnaire responses through exclusions and category assignment. The perception finding requires a defined outcome and the analysis used to compare streams.
```

### Result and short explanation

**Overall result** — Pass (5 of 5 criteria for the survey review).

The review identifies the undocumented steps for selecting students and screening the 4,733 responses down to the 4,586 analyzed. It explains how the selection gap affects interpretation and specifies what readers would need to reproduce the activity classifications and perception comparisons. It leaves the missing procedures unresolved.

## Submission checklist

- [x] The survey review has been executed.
- [x] The actual agent response is recorded verbatim.
- [x] The acceptance criteria and short explanation have been completed.
- [x] The editable skill and completed test report are available locally.
- [ ] The direct GitHub link to the skill's file or folder is included in the assignment's online text, and the instructor has read access.
