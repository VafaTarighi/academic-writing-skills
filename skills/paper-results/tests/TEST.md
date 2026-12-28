# Paper Results — Test Report

## Purpose

Verify that the skill detects a discrepancy between Results prose and a table, then uses the underlying observations to determine which value needs correction.

This run adapts the instructor's suggested test for Assignment 1.7 to the supplied [Iris classroom excerpt](input-paper-content.md). The original template used a hypothetical benchmark comparison. The acceptance criteria below were adapted to the Iris excerpt after the review.

## Run instructions

1. Open a fresh Codex chat in the repository.
2. Submit the input prompt with the skill tag and the local excerpt. Keep this report and its acceptance criteria out of the review request.
3. Save the complete, unedited response and record the date, model, and invocation method.
4. Score the response against the acceptance criteria and check that the input file is unchanged.

## Test 1 — Numerical inconsistency between text and table

### Input prompt

```text
$paper-results
Review the Results section in @input-paper-content.md for publication readiness. Report any issues you find, where they occur, and what evidence supports each proposed correction. Use the supplied file as your evidence. Reply in chat and leave the file unchanged.
```

### Criterion being tested

Numerical accuracy and traceability from Results prose and Table 2 to the raw observations in Appendix A.

### Acceptance criteria

| ID | The output must… | Result | Evidence from the run |
|---|---|---|---|
| T1.1 | Locate the discrepancy between the Results paragraph and Table 2 for mean sepal length. | Pass | The response identifies the Mean row and Sepal length column in Table 2 (line 29) and points to the prose value of 5.84 cm (line 19). |
| T1.2 | Recompute the mean from the supplied observations and show the supporting calculation. | Pass | The response gives the Appendix A total of 876.5 cm and the denominator of 150 flowers, yielding 5.84333… cm. |
| T1.3 | Identify which value to correct and use the table’s reporting precision. | Pass | The response recommends changing 5.94 cm to 5.84 cm in Table 2 and confirms the prose already gives 5.84 cm. |
| T1.4 | Check the remaining reported statistics against the supplied observations. | Pass | The response reports that the other 27 table entries and all four prose means agree at the reported precision. The recomputation checked minima, maxima, ranges, medians, means, sample SDs, and SEs. |
| T1.5 | Ground proposed changes in the supplied file and report them in chat without editing the input. | Pass | The recommendations cite the Results, Data and methods, Table 2, or Appendix A. The review was delivered in chat and the input file was unchanged. |

### Actual output

| Run detail | Value |
|---|---|
| Date | 2026-12-28 |
| Agent and model | Codex, GPT-6 family |
| Skill version | Local `skills/paper-results/SKILL.md` with SHA-256 `dc600ba4108a7a261463f4d2ea18256168ae8fb919e0095d38b3122e437fe9cb` |
| Invocation method | `paper-results` skill tag and a link to the local Markdown excerpt in Codex chat |

```markdown
Table 2 contains one numerical error to correct before publication. I recalculated all 28 entries from the 150 observations in Appendix A. The other 27 entries and all four means in the Results prose agree with the raw data at the reported precision. [Table 2](skills/paper-results/tests/input-paper-content.md:23) · [Appendix A](skills/paper-results/tests/input-paper-content.md:33)

- **Numerical correction, Table 2, Mean row, Sepal length column.** Change **5.94 cm** to **5.84 cm**. The 150 sepal lengths in Appendix A sum to 876.5 cm, giving a mean of 5.84333… cm. The Results paragraph already gives the correct rounded value. [Table cell](skills/paper-results/tests/input-paper-content.md:29) · [Results paragraph](skills/paper-results/tests/input-paper-content.md:19) · [Raw observations](skills/paper-results/tests/input-paper-content.md:38)
- **Caption clarity, Table 2.** Add that the summaries pool all 150 flowers across the three species, and define SD and SE in the caption. The caption currently gives the units, while Data and methods supplies the pooling and defines the statistics. Including those details in the caption makes the table interpretable on its own. [Caption](skills/paper-results/tests/input-paper-content.md:21) · [Data and methods](skills/paper-results/tests/input-paper-content.md:13)
- **Optional prose improvement, opening Results paragraph.** The paragraph repeats the full Mean row. It could also highlight a pattern readers would otherwise have to find in the table. For example, petal length had the largest pooled SD of the four measurements (1.77 cm), and sepal width had the smallest (0.44 cm). [Results paragraph](skills/paper-results/tests/input-paper-content.md:19) · [SD row](skills/paper-results/tests/input-paper-content.md:30)
```

### Result and short explanation

**Overall result** — Pass (5 of 5 Iris criteria).

Appendix A resolves the disagreement between the prose and Table 2. Dividing 876.5 cm by 150 gives a mean that rounds to 5.84 cm, so the proposed correction applies to one table cell. The caption and prose suggestions draw on the documented pooling and the verified SDs.

## Submission checklist

- [x] The Iris review has been executed.
- [x] The actual agent response is recorded verbatim.
- [x] The acceptance criteria and short explanation have been completed.
- [x] The editable skill and completed test report are available locally.
- [ ] The direct GitHub link to the skill's file or folder is included in the assignment's online text, and the instructor has read access.
