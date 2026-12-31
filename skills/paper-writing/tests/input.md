# Classroom study brief

Draft a short research note in English from the four inputs below. Use only these materials. Keep the abstract under 100 words and choose three keywords. Include a compact appendix with the arithmetic behind the means. Return the note, a nine-row execution trace and any evidence issues separately.

## Question

For the flowers in the supplied Iris file, what is the pooled mean sepal length (Q1)? How do the sample means vary by recorded species (Q2)?

## Sources

Use the [classroom adaptation of Brownstein, Adolfsson and Ackerman (2019)](../../paper-results/tests/input-paper-content.md). Its opening attribution, abstract and methods describe the reference study and the scope of the extract. The adaptation identifies the R dataset and CSV source in Appendix A. Only the adaptation is supplied. Attribute it accordingly. The exercise concerns reproducibility of the pooled summary and the additional detail from grouping. A field-wide literature search is outside its scope.

## Method

Perform a descriptive reanalysis. Use one row per flower and check the row identifiers and completeness of the relevant fields. Compute the arithmetic mean of `Sepal.Length` across rows (F1) and within each recorded `Species` (F2). Use centimeters and round means to two decimal places after calculation. Keep comparisons descriptive and confined to this file.

## Data

Use the CSV block in Appendix A of the linked adaptation. Check the pooled value against its Results paragraph and Table 2. Treat the two questions as distinct so their evidence can be updated separately.
