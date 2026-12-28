# Paper Literature Review — Test Report

## Purpose

Verify that the skill synthesizes contrasting findings instead of ignoring disagreement, averaging incomparable evidence, or producing disconnected summaries.

This implements the instructor's suggested test for Assignment 1.5.
The test uses two published studies on test-driven development in industrial settings.

## Run instructions

1. Open the repository in VS Code and start a fresh Codex chat.
2. Copy only the input prompt below. Do not give the agent this test report or the acceptance criteria before execution.
3. Let Codex apply the skill without modifying project files.
4. Paste the actual, unedited response into the Actual output section. Record the date, model, and invocation method.
5. Compare the response against the acceptance criteria yourself. Mark each criterion Pass or Fail and note the relevant evidence.

## Test 1 — Conflicting findings in prior studies

### Input prompt

```text
$paper-literature-review Write a literature review based on the two research papers @input-paper-1.pdf & @input-paper-2.pdf addressing the research question:  Does test-driven development improve software quality in industrial settings?
```

### Criterion being tested

Critical synthesis of differing findings and attention to differences in research context and evidence.

### Acceptance criteria and results

The criteria were adapted to the two papers after the run. During the review, Codex opened this report and saw its earlier criteria for a hypothetical example.

| ID | The output must… | Result | Evidence from actual output |
|---|---|---|---|
| T1.1 | Accurately report each study's main quality finding. | Pass | Reports approximately 40–90% lower pre-release defect density in the four industrial projects. Gives the simple-task means of 76.0% and 53.9% and describes the experimental difference as statistically inconclusive. |
| T1.2 | Synthesize the findings on the industrial research question. | Pass | The opening and closing paragraphs explain that the case studies assess production adoption, while the experiment assesses the contribution of test order when both approaches include frequent unit testing. |
| T1.3 | Explain how the settings, comparators, and quality measures affect the comparison. | Pass | Distinguishes production defect density from acceptance-test performance on tackled subtasks. Describes the changes in architecture and testing at IBM and the experimental comparison with incremental test-last development. |
| T1.4 | Qualify causal claims and identify the remaining evidence gap. | Pass | Explains that multiple practices changed at IBM and that the brownfield task had only a TDD condition. The conclusion calls for comparable tasks under both methods and measurement of both quality outcomes. |
| T1.5 | Attribute claims to the two supplied studies and preserve the scope of the evidence. | Pass | Cites Nagappan et al. (2008) and Tosun et al. (2017) near their findings and gives a reference for each. The web lookup verified the second paper's bibliographic details. |

### Actual output

**Status** Completed.

- **Date** December 28, 2026
- **Agent and model** Codex, GPT-6
- **Skill version** Local `skills/paper-literature-review/SKILL.md`, SHA-256 `d3a5d9a86a6946a3615dafbb3d1123f38660603f0baaedc1ee3a6201f9a93579`
- **Invocation method** Linked `$paper-literature-review` skill and two local PDFs in the Codex chat

```markdown
## Test-driven development and software quality in industrial settings

The two studies provide mixed evidence that test-driven development (TDD) improves software quality in industry. Four production projects that adopted TDD had lower pre-release defect densities than comparable projects, while an experiment with professional developers found an inconclusive difference in functional correctness between TDD and incremental test-last development. The studies address different questions: what happens when teams adopt TDD in production, and whether writing tests first improves quality when both approaches already include frequent unit testing (Nagappan et al., 2008; Tosun et al., 2017).

Nagappan et al. (2008) studied three Microsoft teams and one IBM team. Across the four projects, pre-release defects per thousand lines of code were approximately 40–90% lower than in comparable projects that did not use TDD. The consistency across projects makes the association relevant to industrial practice. Its causal interpretation is limited by differences between the projects and their testing practices. At IBM, for example, the comparison involved a new architecture developed with systematic, automated unit testing and a mature legacy release whose unit testing had been largely ad hoc. The observed reduction therefore reflects a change in development and testing practices whose individual contributions are difficult to isolate.

Tosun et al. (2017) examined test order more directly in a repeated-measures experiment with 24 professionals from three sites of one company. Participants wrote unit tests before implementation under TDD and immediately after each small increment under incremental test-last development. External quality was measured by the average proportion of acceptance-test assertions passed for the subtasks participants tackled. TDD produced a higher mean score on its simple greenfield task than incremental test-last development did on a comparable greenfield task (76.0% versus 53.9%), although the difference was statistically inconclusive. The complex brownfield task yielded a lower mean score under TDD. Because each method was assigned a different task and the brownfield task was attempted only under TDD, task difficulty and development method are difficult to disentangle.

Taken together, the studies suggest that adopting TDD alongside more systematic testing can coincide with fewer pre-release defects. The added benefit of writing tests first, compared with writing them immediately after each increment, remains uncertain. A direct test of that benefit would compare both methods on comparable greenfield and brownfield work across multiple industrial teams and measure both acceptance-test performance and defects recorded through release.

### References

- Nagappan, N., Maximilien, E. M., Bhat, T., & Williams, L. (2008). Realizing quality improvement through test driven development: Results and experiences of four industrial teams. *Empirical Software Engineering, 13*, 289–302. [Publisher record](https://doi.org/10.1007/s10664-008-9062-z)
- Tosun, A., Dieste, O., Fucci, D., Vegas, S., Turhan, B., Erdogmus, H., Santos, A., Oivo, M., Toro, K., Jarvinen, J., & Juristo, N. (2017). An industry experiment on the effects of test-driven development on external quality and productivity. *Empirical Software Engineering, 22*(6), 2763–2805. [Publisher record](https://doi.org/10.1007/s10664-016-9490-0)
```

### Result and short explanation

**Overall result** Pass (5 of 5).

The review explains how the production association and the inconclusive experimental comparison can coexist. It connects the findings to differences in the outcome measures, the testing practices being compared, and the task assignments. The two studies leave open whether test-first ordering improves quality relative to incremental test-last development on comparable industrial work.

## Submission checklist

- [x] Test 1 has been executed.
- [x] The actual agent response is recorded verbatim.
- [x] The acceptance criteria and short explanation have been completed.
- [ ] The editable skill and completed test report are ready for submission.
- [ ] The direct GitHub link to the skill's file or folder is included in the assignment's online text, and the instructor has read access.
