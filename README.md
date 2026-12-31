# Academic writing skills

[**Paper Writing**](skills/paper-writing/SKILL.md) coordinates nine section skills for the Research Methodology course. Give it one research brief or an existing manuscript. It can draft the paper, review it against the same criteria, or update affected sections when a finding changes.

[Sample input](skills/paper-writing/tests/input.md) · [Source and data](skills/paper-results/tests/input-paper-content.md) · [Trial report](skills/paper-writing/tests/TEST.md)

## Run the classroom example

1. Open the repository root or the extracted ZIP folder in Codex. The `.agents/skills/` symlinks let Codex discover the skills.
2. Start a fresh chat. Paste the request below. The sample links to the data, so you only need one prompt. No PDF, network access or package installation is needed for this example.
3. Compare the answer with the [trial report](skills/paper-writing/tests/TEST.md) after the run. Check the calculation, section handoffs and any evidence issues. Wording can vary.

```text
$paper-writing Draft the research note requested by
skills/paper-writing/tests/input.md. Follow its source link.
Reply in chat and leave the inputs unchanged.
```

**Then test a withdrawal** in the same chat. This is a hypothetical update to the evidence available for reporting.

```text
$paper-writing Revise the note. For this exercise, the species labels
are no longer cleared for analysis. Withdraw F2. All sepal lengths and row
identifiers remain valid. Return the revised note, what changed and why,
and any question you need answered. Leave the input files unchanged.
```

**برای اجرای نمونه** پوشهٔ اصلی را در کدکس باز کنید و در یک گفت‌وگوی تازه، درخواست اول را بفرستید. سپس درخواست دوم را در همان گفت‌وگو اجرا کنید. در [گزارش آزمون](skills/paper-writing/tests/TEST.md) می‌توانید مسیر استفاده از هر ۹ مهارت و اثر حذف یک یافته بر بخش‌های مقاله را ببینید.

## Use your own research

Supply what you have under the four headings below, as text or file paths. Add the venue, language, length, citation style and an existing draft if available.

```text
$paper-writing Draft a complete paper.
Question — objective, setting and comparison
Sources — papers or attributed notes with relevant passages
Method — study stage, design, procedure and analysis
Data — observations or outputs, units, limitations and conflicting evidence
Flag missing evidence separately and show how each section was produced.
```

For an evaluation, point to the existing text and any evidence that can be checked.

```text
$paper-writing Review my manuscript and its supporting files. Apply all nine
guides. Rank issues by consequence, cite the affected passages, distinguish
contradictions from missing evidence and suggest specific repairs.
Leave my draft unchanged.
```

## Run one section independently

Invoke the relevant skill in a new chat. For example, start with `$paper-results Check the Results in skills/paper-results/tests/input-paper-content.md against Appendix A.`

| Guide in execution order | What to provide |
| --- | --- |
| [1. Literature review](skills/paper-literature-review/SKILL.md) | Question and sources or attributed notes |
| [2. Methodology](skills/paper-methodology/SKILL.md) | Objectives, design, procedure and analysis records |
| [3. Results](skills/paper-results/SKILL.md) | Questions, method and supporting outputs |
| [4. Appendices](skills/paper-appendices/SKILL.md) | Findings, detailed exhibits and sharing constraints |
| [5. Introduction](skills/paper-introduction/SKILL.md) | Prior work, gap, objective and study scope |
| [6. Conclusion](skills/paper-conclusion/SKILL.md) | Objectives, findings and limitations |
| [7. Abstract](skills/paper-abstract/SKILL.md) | Checked manuscript or study summary and word limit |
| [8. Title](skills/paper-title/SKILL.md) | Abstract, scope and design |
| [9. Keywords](skills/paper-keywords/SKILL.md) | Title, abstract, method and indexing rules |

The [main skill](skills/paper-writing/SKILL.md) specifies how each output feeds later sections. The sample uses the attributed classroom adaptation already included with the Results skill. Its table contains an intentional classroom discrepancy. The example makes no claim of an error in the original article.
