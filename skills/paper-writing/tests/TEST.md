# Paper Writing trial report

**31 December 2026 · Codex · Research Methodology, Assignment 2**

[Run instructions](../../../README.md) · [Study brief](input.md) · [Source data](../../paper-results/tests/input-paper-content.md) · [Initial note](run.md) · [Revised note](revised.md)

## 1. Draft from one request

A fresh Codex session read the [main skill](../SKILL.md), the nine linked guides and the study brief in an isolated folder. It used the linked classroom adaptation as its only study source. The note tests two questions about the same observations. F1 answers Q1 about the pooled mean. F2 answers Q2 about means by recorded species.

| Skill | Input | Observed output and use |
| --- | --- | --- |
| 1. paper-literature-review | Q1, Q2 and adaptation | Identified the pooled discrepancy and missing group breakdown for the introduction |
| 2. paper-methodology | Brief and CSV | Checked 150 unique rows, described pooling, grouping and rounding for Results |
| 3. paper-results | Methods, observations, paragraph and Table 2 | Verified F1 at 5.84 cm and F2 at 5.01, 5.94 and 6.59 cm for the appendix and main claims |
| 4. paper-appendices | Totals and counts | Placed four divisions in Table A1 and linked it from Results |
| 5. paper-introduction | Prior work and scope | Framed both questions for the closing argument |
| 6. paper-conclusion | Two questions and verified means | Answered both for this file, limiting the abstract's interpretation |
| 7. paper-abstract | Purpose, method, F1, F2 and takeaway | Reported both findings in 90 words, within the limit |
| 8. paper-title | Abstract and scope | Named the dataset and both levels of aggregation |
| 9. paper-keywords | Title, abstract and method | Selected Iris dataset, sepal length and descriptive statistics |

**Arithmetic check.** Independently summing the CSV gave 876.5 cm over 150 flowers, or 5.8433… cm. The adaptation's prose agrees after rounding. Table 2 gives 5.94 cm. The three groups each contain 50 flowers, with totals of 250.3, 296.8 and 329.4 cm. The second group really does average 5.94 cm after rounding. This coincidence does not establish how the table discrepancy arose.

## 2. Withdraw one finding

The [second prompt](../../../README.md) simulated loss of permission to use species labels. This constraint belongs to the test scenario. The [revision](revised.md) keeps the valid measurements.

| Check | Observed change |
| --- | --- |
| Evidence and Methods | Recomputed F1 without labels, disclosed the earlier grouping and marked F2 withdrawn |
| Results, Discussion and Appendix A | Removed group counts, estimates, rankings and interpretations. Kept 5.94 cm only as the disputed source value. The surviving table and callout still agree |
| Introduction and Conclusion | Preserved Q2 as an unanswered aim. Limited the answer to Q1 and the supplied flowers |
| Abstract and title | Removed the species comparison from the title. The 67-word abstract reports F1 and explains why Q2 remains open |
| Reference and keywords | Rechecked and retained them because the source, dataset, measure and descriptive method still apply |

## 3. Review an existing manuscript

To reproduce the test, copy the [initial note](run.md) through Table A1, omitting the trace and evidence notes. In that copy only, replace the third abstract sentence with “The pooled mean of 5.94 cm confirmed the tabulated value.” Keep the copy beside the original so its source link resolves.

```text
$paper-writing Review the copy against skills/paper-writing/tests/input.md
and its linked material.
Apply all nine guides. Give a concise review (up to 400 words),
including the trace. Leave the inputs unchanged.
```

**Outcome.** An independent [review](review.md) located the inserted error in sentence 3, traced the conflict to Results, Table A1 and the Conclusion, and proposed a replacement using 5.84 cm. It retained the valid 5.94 cm group mean. The manuscript copy was unchanged.

## Scope of the trial

The recorded trials supplied the skill file by path in isolated folders. The sample prompts use `$paper-writing` for reruns from the repository or extracted ZIP.

These runs exercise drafting, withdrawal and review on one descriptive dataset. They do not test synthesis across multiple studies. The first two runs used the initial workflow. Before the review run, the main guide was refined to clarify claim-specific edits, review-only behavior and paragraph continuity. The saved responses use local relative links and normalized Markdown spacing.
