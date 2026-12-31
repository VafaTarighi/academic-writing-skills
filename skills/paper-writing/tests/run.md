# Pooled and species-specific mean sepal lengths in the R Iris dataset

## Abstract

A classroom adaptation reports two different pooled means for sepal length in the R Iris dataset. We recalculated the arithmetic mean across 150 flowers and within each recorded species to check the pooled summary and compare groups. The pooled mean of 5.84 cm agreed with the prose but differed from the tabulated 5.94 cm. Among 50 flowers per species, means were 5.01 cm for *Iris setosa*, 5.94 cm for *Iris versicolor* and 6.59 cm for *Iris virginica*. Only the *I. setosa* mean fell below the pooled value in this file.

**Keywords** Iris dataset, sepal length, descriptive statistics

## Introduction

A pooled mean can summarize a collection of flowers while obscuring differences among species. The classroom adaptation of Brownstein, Adolfsson and Ackerman (2019) describes an exploratory study of nine R datasets. Its Iris excerpt pools measurements across three species, and its prose and table disagree on mean sepal length. We asked which pooled mean the supplied observations reproduce and how the sample means vary by recorded species.

## Methods

We reanalyzed the CSV in the adaptation’s Appendix A, which identifies the data as R’s `datasets::iris` exported by Rdatasets. We treated each row as one flower, checked `rownames` for duplicates and gaps, and checked for numeric `Sepal.Length` values and nonempty `Species` labels. We divided total sepal length in centimeters by the flower count, first across all rows and then within each recorded species. We rounded means to two decimal places after division and compared the pooled result with the adaptation’s Results paragraph and Table 2.

## Results

All 150 identifiers occurred once, from 1 through 150. Every row had a numeric sepal length and a species label. Table A1 in this note’s appendix gives the arithmetic for both questions.

**Pooled mean.** Across all 150 flowers, mean sepal length was 5.84 cm. This matched the adaptation’s Results paragraph. Its Table 2 reported 5.94 cm for the same quantity.

**Means by species.** Each group contained 50 flowers. Mean sepal length was lowest for *I. setosa* (5.01 cm), intermediate for *I. versicolor* (5.94 cm) and highest for *I. virginica* (6.59 cm).

## Discussion

With equal group sizes, each species contributed one third of the weight to the pooled mean. The *I. versicolor* mean rounded to the same value as the adaptation’s disputed table entry. That numerical agreement alone cannot explain how the entry arose.

## Conclusion

The supplied file reproduces the pooled mean of 5.84 cm in the adaptation’s prose. Reporting the group means alongside it shows that *I. setosa* fell below the pooled mean while *I. versicolor* and *I. virginica* exceeded it. These comparisons describe only the flowers in this file.

## References

[Classroom adaptation](../../paper-results/tests/input-paper-content.md) of Brownstein, N. C., Adolfsson, A., & Ackerman, M. (2019). Descriptive statistics and visualization of data from the R datasets package with implications for clusterability. *Data in Brief, 25*, 104004. Iris excerpt and accompanying CSV in Appendix A.

## Appendix A. Calculation of mean sepal lengths

**Table A1.** Each mean equals the sum of recorded sepal lengths divided by the number of flowers in the indicated group, rounded after division.

| Flowers | Total length (cm) ÷ count | Mean length (cm) |
| --- | ---: | ---: |
| All | 876.5 ÷ 150 | 5.84 |
| *I. setosa* | 250.3 ÷ 50 | 5.01 |
| *I. versicolor* | 296.8 ÷ 50 | 5.94 |
| *I. virginica* | 329.4 ÷ 50 | 6.59 |

---

# Execution trace

| Skill | Input | Output or decision | Downstream use |
| --- | --- | --- | --- |
| 1. paper-literature-review | Questions and supplied adaptation | Identified conflicting pooled summaries and the lack of grouped means in the excerpt | Introduction, discussion and reference |
| 2. paper-methodology | Brief and Appendix A CSV | Verified identifiers and relevant fields, then calculated pooled and grouped means separately | Methods and denominators for both findings |
| 3. paper-results | Calculations, Results paragraph and Table 2 | Q1 → F1 supported by 150 rows, 5.84 cm. Q2 → F2 supported by three groups of 50, 5.01, 5.94 and 6.59 cm in species order | Results, appendix, discussion and closing claims |
| 4. paper-appendices | Totals and counts for F1 and F2 | Retained findings in the body and placed divisions in Table A1 | Results callout and arithmetic check |
| 5. paper-introduction | Excerpt, discrepancy and analysis scope | Defined the reproducibility question and the species comparison | Objectives for conclusion and abstract |
| 6. paper-conclusion | Both objectives and checked findings | Answered both for this file, preserving the distinction between prose and table | Abstract takeaway |
| 7. paper-abstract | Design, findings and scope | Summarized both questions and the discrepancy in 90 words | Title and keywords |
| 8. paper-title | Abstract and sample limits | Named the measure, aggregation levels and dataset | Heading and indexing terms |
| 9. paper-keywords | Title, abstract, methods and three-term limit | Selected one term each for dataset, measure and analysis | Keyword line |

# Evidence issues

- **Q1.** The adaptation’s Results paragraph gives 5.84 cm. Table 2, row “Mean,” column “Sepal length,” gives 5.94 cm. The CSV yields 876.5 ÷ 150 = 5.8433… cm, supporting 5.84 cm. The cause of the discrepancy remains unknown. Only the adaptation was consulted, so this finding concerns that extract alone.
- **Q2.** The species means were calculated independently from the CSV. The 5.94 cm result for *I. versicolor* remains supported regardless of the conflicting pooled entry.
