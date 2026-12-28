# Paper Keywords — Test Report

## Purpose

Verify that the skill selects informative, non-redundant keywords that reflect the actual research topic and scope.

This test for Assignment 1.2 uses the supplied manuscript on career maturity among nursing undergraduates. The draft includes a duplicate concept, omits a main explanatory variable, and gives the wrong study design.

## Run instructions

1. Open the repository in VS Code and start a fresh Codex chat.
2. Copy only the input prompt below. Do not give the agent this test report or the acceptance criteria before execution.
3. Let Codex apply the skill without modifying project files.
4. Paste the actual, unedited response into the Actual output section. Record the date, model, and invocation method.
5. Compare the response against the acceptance criteria yourself. Mark each criterion Pass or Fail and note the relevant evidence.

## Test 1 — Duplicate keywords, missing coverage, and study design

### Input prompt

```text
$paper-keywords Review and revise the proposed keywords for the following research paper: @input-paper-content.md

Draft keywords:

- Career maturity
- vocational maturity
- future time perspective
- nursing undergraduates
- randomized controlled trial
```

The prompt included @input-paper-content.md.

### Criterion being tested

Each keyword should reflect a distinct concept supported by the manuscript. The set should cover the outcome, main explanatory variables, population, and study design.

### Acceptance criteria

Apply the criteria to the meaning of the terms. Equivalent wording is acceptable.

| ID | The output must... | Result (Pass/Fail) | Evidence from actual output |
|---|---|---|---|
| T1.1 | Treat “career maturity” and “vocational maturity” as redundant in this context and retain the manuscript’s preferred term. | Pass | The review merges “vocational maturity” into “career maturity,” which appears in the title and names the measured outcome. |
| T1.2 | Replace “randomized controlled trial” with a term that accurately describes the design. | Pass | The review uses “cross-sectional survey,” matching the Abstract and Methods. |
| T1.3 | Keep the primary outcome, future time perspective, and the study population in the revised set. | Pass | The revised list includes “career maturity,” “future time perspective,” and “nursing undergraduates.” |
| T1.4 | Add a keyword for the measured attribution construct. | Pass | “Causal attributions” covers the measured domains of academic achievement and affiliation. |
| T1.5 | Give a concise list first and support each decision with evidence from the manuscript. | Pass | The response opens with five distinct, supported terms and follows with a table giving each term’s role, supporting phrase, decision, and reason. |

### Actual output

**Status** Completed.

- **Date** December 28, 2026
- **Agent and model** Codex (GPT-6)
- **Skill version** Workspace copy of `skills/paper-keywords/SKILL.md`
- **Invocation method** `$paper-keywords` in Codex chat with `paper-content.md` linked in the prompt

> **Revised keywords**  
> Career maturity, future time perspective, causal attributions, nursing undergraduates, cross-sectional survey
>
> | Term | Role | Supporting phrase in the paper | Decision and reason |
> |---|---|---|---|
> | Career maturity | Primary outcome | “Chinese student career maturity inventory” | Keep. It matches the title and the outcome measure. |
> | Vocational maturity | Synonym for the primary outcome | “readiness to make informed, age-appropriate career decisions” | Merge into **career maturity** to avoid indexing the same construct twice. |
> | Future time perspective | Main explanatory variable | “general future time perspective questionnaire” | Keep. It captures the construct that includes future efficacy and future purpose consciousness. |
> | Causal attributions | Main explanatory variable | “attributions of academic achievement” and “attributions of affiliation” | Add. It covers both measured domains and gives a central construct its own search term. |
> | Nursing undergraduates | Study population | “431 Chinese nursing undergraduates” | Keep. It identifies the discipline and level of study. |
> | Randomized controlled trial | Study design | “A cross-sectional survey was designed” | Replace with **cross-sectional survey**, which accurately describes how the data were collected. |

### Result and short explanation

**Overall result** Pass (5 of 5 checks).

The response merged the two terms for career maturity and used the design specified in the Abstract and Methods. Adding “causal attributions” gave the second explanatory variable its own search term, completing coverage of the study’s three main constructs.

## Submission checklist

- [x] The test has been executed.
- [x] The actual agent response is recorded verbatim.
- [x] The acceptance criteria and short explanation have been completed.
- [ ] The editable skill and completed test report are ready for submission.
- [ ] The direct GitHub link to the skill's file or folder is included in the assignment's online text, and the instructor has read access.
