# Jui Park · 박주이

[한국어](https://github.com/parkjui92) · **English**

**Science and technology policy × AI**<br>
I evaluate public R&D programs in Korea and study what AI systems miss when reviewing government budgets. I work at Hanyang University’s Science and Technology Policy Institute and Step to Policy.

**Selected research** · [Findings, methods and limitations](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md)

- [What do AI systems miss in a government budget proposal?](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md#ai-and-budget-review)
- [Do identical performance figures mean two R&D programs achieved the same results?](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md#program-performance)
- [Did regional R&D spending rise after special zone designation?](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md#regional-rd-spending)
- [Can a grant number link a paper to a government budget line?](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md#tracing-research-funding)

**Try in your browser** · [Compare budget tables](https://parkjui92.github.io/won-diff/) · [Search Korean Cabinet meetings](https://korea-cabinet-stp.parkjui92.workers.dev/)

**30-second demos** · [Policy reports](https://github.com/parkjui92/policy-research-kit#30초-소개) · [Proofreading](https://github.com/parkjui92/paper-proofread#30초-소개) · [De-identification](https://github.com/parkjui92/deident#30초-소개)

Most examples, source documents and interfaces are in Korean.

[Multi-agent workflows](#multi-agent-workflows) · [Agent skills](#agent-skills) · [Tools](#tools) · [Data and benchmarks](#data-and-benchmarks) · [Contact](#contact)

## Multi-agent workflows

These Claude Code plugins divide research, drafting and review among agents. The technology assessment plugin also supports Codex.

| Task | Plugin |
|---|---|
| Write and review policy reports and briefs | [policy-research-kit](https://github.com/parkjui92/policy-research-kit) |
| Draft social science papers and respond to peer reviewers | [socsci-paper-kit](https://github.com/parkjui92/socsci-paper-kit) |
| Assess the impacts of a technology and compare policy options | [technology-assessment](https://github.com/parkjui92/technology-assessment) |
| Check budget proposals and final accounts for arithmetic errors and overlooked issues | [budget-review-open](https://github.com/parkjui92/budget-review-open) |
| Write R&D project proposals | **Private** · [Request access by email](mailto:parkjui92@gmail.com?subject=Access%20request%20for%20the%20R%26D%20proposal%20writing%20workflow) |

## Agent skills

| Task | Skill |
|---|---|
| Locate cited sources and check excerpts against the originals | [fact-verify](https://github.com/parkjui92/fact-verify) |
| Proofread Korean manuscripts and explain each edit | [paper-proofread](https://github.com/parkjui92/paper-proofread) |
| Apply policy report writing guidelines and review drafts | [report-rules](https://github.com/parkjui92/report-rules) |
| Turn a long report into a brief of one to eight pages | [report-to-brief](https://github.com/parkjui92/report-to-brief) |
| Draft a document using an institution’s template | [form-tailor](https://github.com/parkjui92/form-tailor) |
| Create Korean-language figures for reports and papers | [doc-figure](https://github.com/parkjui92/doc-figure) |
| Build lecture slides that can be edited in a browser | [lecture-slides](https://github.com/parkjui92/lecture-slides) |
| Review the rationale, performance indicators and budgets of public R&D programs | [rnd-eval-skills](https://github.com/parkjui92/rnd-eval-skills) |

## Tools

| Task | Repository |
|---|---|
| Compare papers and check claims against the original text | [literature-review](https://github.com/parkjui92/literature-review) |
| Review logic models and performance indicators for R&D programs | [rnd-program-logic](https://github.com/parkjui92/rnd-program-logic) |
| Check a difference-in-differences design and estimate policy effects | [policy-did](https://github.com/parkjui92/policy-did) |
| Align units and identify changes in budget tables | [won-diff](https://github.com/parkjui92/won-diff) |
| De-identify sensitive information in documents on your computer | [deident](https://github.com/parkjui92/deident) |
| Find open-source tools for each stage of research | [awesome-research-stages](https://github.com/parkjui92/awesome-research-stages) |

## Data and benchmarks

| Resource | What you can do |
|---|---|
| [Korean Cabinet agendas and opening remarks](https://github.com/parkjui92/korea-cabinet-stp) | [Search online and download CSV files](https://korea-cabinet-stp.parkjui92.workers.dev/) |
| [Policy research commissioned by central and local governments](https://github.com/parkjui92/prism-db) | Collect records through the PRISM API and search them locally |
| [Science, technology and R&D statistics](https://github.com/parkjui92/kr-sti-data) | Retrieve statistics from KOSIS and NABOSTATS and save them as CSV files |
| [Papers funded by Korean government R&D grants](https://github.com/parkjui92/kr-grant-trace) | Look up papers in OpenAlex by grant number and export the results to CSV |
| [Policy issue benchmark](https://github.com/parkjui92/policy-benchmark) | Compare which issues AI models identified or missed in budget proposals |

<details>
<summary><b>Getting started with technology assessment</b> · Claude Code and Codex</summary>

Follow the [installation instructions](https://github.com/parkjui92/technology-assessment#설치). Provide a project brief and try this prompt.

> Read the brief and define the scope of the technology assessment. List the questions to investigate. For each affected group, identify what additional evidence we need and whose views we should seek.

</details>

<details>
<summary>Examples and verification methods</summary>

- [Trace a report summary back to its sources](https://github.com/parkjui92/policy-research-kit/blob/main/docs/evidence-trace.md) · [Match claims to evidence](https://github.com/parkjui92/fact-verify/blob/main/references/ledger.md)
- [View a program logic model](https://github.com/parkjui92/rnd-program-logic/blob/main/examples/nano2020/out/logic_model.svg) · [Check reported figures](https://github.com/parkjui92/rnd-eval-skills/blob/main/docs/numeric-check.md)
- [Examine a case without a comparison group](https://github.com/parkjui92/policy-did#같은-자료에-비교군이-없다면) · [Match grant numbers to funding records](https://github.com/parkjui92/kr-grant-trace/blob/main/docs/nano-case.md)

</details>

<details>
<summary><b>First time using Claude Code?</b> Proofread a paragraph in Korean</summary>

Install [paper-proofread](https://github.com/parkjui92/paper-proofread#설치) in a terminal.

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/parkjui92/paper-proofread.git ~/.claude/skills/paper-proofread
```

Restart Claude Code, paste a paragraph in Korean and ask it to proofread the paragraph and explain the changes in a table.

</details>

## Contact

For research and collaboration, email [parkjui92@gmail.com](mailto:parkjui92@gmail.com). To report a problem, open an issue in the relevant repository. Check each repository for its data use terms.

[한국어 프로필](https://github.com/parkjui92)
