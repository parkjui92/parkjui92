# Science and technology policy × AI

**Jui Park** · [English profile](https://github.com/parkjui92/parkjui92/blob/main/README.en.md) · [한국어 프로필](https://github.com/parkjui92)

## AI and budget review

**What do AI systems miss in a government budget proposal?**

In a pilot study of Korea’s 2026 budget proposal, all eight responses on support for small businesses identified gaps in coverage tied to payment methods. Only one fully addressed how to check whether the subsidy actually reduced costs and use that evidence to redesign the program.

I gave four models the same source materials for three programs, twice each, with search and tools disabled. A single reviewer scored the 24 responses without seeing model names. For each program, I selected four issues from a National Assembly Budget Office report and withheld the report from the models.

- **Evidence quality.** The reviewer checked the facts, calculations, citations and reasoning in each recommendation. **143 of 144** passed.
- **Issue coverage.** Across **96** opportunities to address a reference issue, the models addressed **46** in full, **26** in part and missed **24**. Full credit required linking a cause to a risk or asking a question that directly tested the issue.

The first measure checks what the models wrote. The second also counts what they left out. This pilot covered only three programs. To reproduce the totals, run `python3 reproduce.py` from the repository root. The original responses are unavailable for independent rescoring.

[Study design and sources](https://github.com/parkjui92/policy-benchmark#실험과-판정-방법) · [Ratings](https://github.com/parkjui92/policy-benchmark/blob/main/data/ratings.json) · [Recalculate the totals](https://github.com/parkjui92/policy-benchmark/blob/main/reproduce.py)

## Program performance

**Do identical performance figures mean two R&D programs achieved the same results?**

Six of ten programs reported the same indicator, target and result. Each reported **100.5%** of its target. The figures alone cannot tell us how much each program contributed.

I selected one indicator per program from the Ministry of SMEs and Startups’ 2026 budget documents. For 2024, I divided the reported result by the target, multiplied by 100 and rounded to one decimal place. All ten rates matched. For example, the six programs reported a result of 0.370 against a target of 0.368.

Before attributing outcomes to individual programs, check which firms the indicator covers and when each program began. I selected programs with complete figures, so this exercise cannot estimate the error rate across all programs.

[Compare the programs in Korean](https://korea-cabinet-stp.parkjui92.workers.dev/research/#performance) · [Ten rows of data](https://github.com/parkjui92/rnd-eval-skills/blob/main/impact-claim-check/examples/mss-2026.csv) · [Source pages and checks](https://github.com/parkjui92/rnd-eval-skills/blob/main/docs/mss-2026.md)

## Regional R&D spending

**Did regional R&D spending rise after special zone designation?**

The estimates were positive, but **all three approximate 95% confidence intervals included zero**. The evidence is consistent with both a small decline and an increase in regional spending.

I used a staggered difference-in-differences design to compare government R&D spending across regions as they received their first special R&D zone designation. The baseline compared newly designated regions with those that had yet to receive a designation. The estimate was **0.030 log points**, with an interval from **−0.010 to 0.070**. I repeated the analysis using only regions that remained undesignated as controls, then separately excluded 2024, when spending classifications changed.

The designations apply to local areas, while the spending data cover entire provinces or metropolitan cities. That mismatch can mask local changes. The small number of regions also limits the precision of the intervals.

[Chart in Korean](https://korea-cabinet-stp.parkjui92.workers.dev/research/#effect) · [Estimates and rerun instructions](https://github.com/parkjui92/policy-did/blob/main/examples/public-results.md) · [Saved estimates](https://github.com/parkjui92/policy-did/blob/main/examples/public-results.json)

## Tracing research funding

**Can a grant number link a paper to a government budget line?**

I found **two grant numbers across three papers** on nanotechnology and materials. The papers establish which grants the authors acknowledged. The available records leave the connection to Korea’s 2018 budget line `1139-401` unresolved.

I compared the funding statements in the papers with grant records and budget tables. Two papers cited the same grant. The third cited a different grant that matched a record in a partial extract from Korea’s National Science & Technology Information Service. The record lacked the accounting category and detailed budget code needed to confirm the link.

Two budget sources also showed conflicting units for the same figure. I left both the amount and the number of papers attributable to this budget line undetermined. An official allocation record connecting the grant, ministry, fiscal year, account and program code would allow a further check.

[Timeline in Korean](https://korea-cabinet-stp.parkjui92.workers.dev/research/#funding) · [Paper and grant records](https://github.com/parkjui92/kr-grant-trace/blob/main/docs/nano-case.md) · [Budget sources](https://github.com/parkjui92/kr-sti-data/blob/main/docs/budget-record.md)

[Back to Jui Park’s profile](https://github.com/parkjui92/parkjui92/blob/main/README.en.md)
