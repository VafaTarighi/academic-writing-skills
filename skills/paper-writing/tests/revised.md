# Recalculating the pooled mean sepal length in the R Iris dataset

## Abstract

A classroom adaptation reports two different pooled means for sepal length in the R Iris dataset. To determine which value the supplied observations reproduce, we calculated the arithmetic mean across 150 flowers. The pooled mean of 5.84 cm agreed with the prose but differed from the tabulated 5.94 cm. The original question about variation by species remains unanswered because the labels are no longer cleared for analysis.

**Keywords** Iris dataset, sepal length, descriptive statistics

## Introduction

When a text and a table report different means for the same sample, the underlying measurements can establish which value readers can reproduce. The classroom adaptation of Brownstein, Adolfsson and Ackerman (2019) describes an exploratory study of nine R datasets. Its Iris excerpt gives conflicting values for pooled mean sepal length. Our original questions concerned which value the supplied observations reproduce and how sample means vary by recorded species. The present analysis addresses the first question.

## Methods

We reanalyzed the CSV in the adaptation’s Appendix A, which identifies the data as R’s `datasets::iris` exported by Rdatasets. We treated each row as one flower, checked `rownames` for duplicates and gaps, and checked that every `Sepal.Length` value was numeric. We divided total sepal length in centimeters by the flower count, rounded the mean to two decimal places after division and compared it with the adaptation’s Results paragraph and Table 2.

We originally also calculated means within recorded species. We withdrew that analysis when clearance to use the labels ended. The pooled calculation used only row identifiers and sepal lengths.

## Results

All 150 identifiers occurred once, from 1 through 150. Every row had a numeric sepal length. Across all 150 flowers, mean sepal length was 5.84 cm (Appendix A, Table A1). This matched the adaptation’s Results paragraph. Its Table 2 reported 5.94 cm for the same quantity.

## Discussion

The sum and count reproduce the value in the prose to two decimal places. Rounding the same quotient to that precision cannot explain the conflicting table entry. The supplied extract does not establish how the discrepancy arose.

## Conclusion

For the 150 flowers in this file, the reproducible pooled mean sepal length is 5.84 cm. How sample means vary by species remains unresolved under the current restriction on label use.

## References

[Classroom adaptation](../../paper-results/tests/input-paper-content.md) of Brownstein, N. C., Adolfsson, A., & Ackerman, M. (2019). Descriptive statistics and visualization of data from the R datasets package with implications for clusterability. *Data in Brief, 25*, 104004. Iris excerpt and accompanying CSV in Appendix A.

## Appendix A. Calculation of the pooled mean sepal length

**Table A1.** Pooled arithmetic mean for all flowers in the supplied CSV.

| Total sepal length (cm) | Flower count | Division (cm) | Rounded mean (cm) |
| ---: | ---: | ---: | ---: |
| 876.5 | 150 | 876.5 ÷ 150 = 5.8433… | 5.84 |

---

# What changed and why

**Q1 remains answered.** F1 is supported by a fresh calculation using the two permitted fields. The 5.94 cm figure remains solely as the conflicting pooled value in the adaptation’s Table 2, row “Mean,” column “Sepal length.”

**Q2 remains open.** F2 was withdrawn because the labels are no longer cleared for analysis. The revision removes all group values, counts, rankings and interpretations derived from them. It retains the original aim and a brief account of the prior procedure.

## Revision trace

| Skill | Input and decision | Consequence |
| --- | --- | --- |
| 1. paper-literature-review | Rechecked the adaptation’s scope and conflicting summaries | Retained the reference unchanged because the source is the same |
| 2. paper-methodology | Rechecked identifiers and lengths under the new restriction | Preserved the pooled procedure and disclosed the withdrawal |
| 3. paper-results | Recalculated F1 independently of labels and retired F2 | Retained the pooled discrepancy and rewrote the discussion without group comparisons |
| 4. paper-appendices | Checked permitted arithmetic | Removed group rows and narrowed the caption and callout. The sole table remains A1 |
| 5. paper-introduction | Reconciled the original aims with clearance | Preserved both questions and limited the available answer to Q1 |
| 6. paper-conclusion | Rechecked F1 and the status of Q2 | Retained the file-specific answer and identified the open question |
| 7. paper-abstract | Rewrote the summary around F1 and the restriction | Removed group findings and checked the 67-word abstract |
| 8. paper-title | Checked the heading against the revised scope | Limited the title to recalculating the pooled mean |
| 9. paper-keywords | Rechecked all three terms against the revision | Retained them unchanged because each still describes the dataset, measure or method |

# Questions

No clarification is needed for the pooled analysis. Reopening Q2 would require clearance to use species labels linked to the flower records.
