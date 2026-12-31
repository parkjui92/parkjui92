<p><picture><source media="(max-width: 980px)" srcset="assets/identity-compact.png"><img width="100%" src="assets/identity.png" alt="박주이 Jui Park · 한양대학교 과학기술정책연구소 · 정책한걸음"></picture></p>

**한국어** · [English](https://github.com/parkjui92/parkjui92/blob/main/README.en.md)

**과학기술정책 × AI**<br>
정부 R&D 사업의 성과를 분석하고, AI가 예산안을 검토할 때 어떤 쟁점을 놓치는지 연구합니다. 연구에 쓰는 도구와 데이터를 공개합니다.

**대표 연구** · [Research summaries in English](https://github.com/parkjui92/parkjui92/blob/main/RESEARCH.en.md)

- [AI는 정부 예산안에서 어떤 쟁점을 놓칠까?](https://github.com/parkjui92/policy-benchmark#먼저-읽을-결과)
- [목표 달성도가 같으면 R&D 사업 성과도 같을까?](https://korea-cabinet-stp.parkjui92.workers.dev/research/#performance)
- [강소특구 지정 뒤 지역 R&D 집행액이 늘었을까?](https://korea-cabinet-stp.parkjui92.workers.dev/research/#effect)
- [논문에 적힌 과제번호로 정부 예산까지 추적할 수 있을까?](https://korea-cabinet-stp.parkjui92.workers.dev/research/#funding)

**바로 쓰기**　[예산표 비교](https://parkjui92.github.io/won-diff/) · [국무회의 검색](https://korea-cabinet-stp.parkjui92.workers.dev/)<br>
**30초 영상**　[보고서](https://github.com/parkjui92/policy-research-kit#30초-소개) · [교정](https://github.com/parkjui92/paper-proofread#30초-소개) · [비식별화](https://github.com/parkjui92/deident#30초-소개)

<p><a href="https://github.com/parkjui92/prism-db" title="자료 찾기 · prism-db"><picture><source media="(max-width: 980px)" srcset="assets/stage0-compact.png"><img width="20%" src="assets/stage0.png" alt="연구 단계별 도구 · 자료 찾기 · prism-db · literature-review"></picture></a><a href="https://github.com/parkjui92/policy-did" title="설계·분석 · policy-did"><picture><source media="(max-width: 980px)" srcset="assets/stage1-compact.png"><img width="20%" src="assets/stage1.png" alt="설계·분석 · policy-did · rnd-program-logic"></picture></a><a href="https://github.com/parkjui92/policy-research-kit" title="집필 · policy-research-kit"><picture><source media="(max-width: 980px)" srcset="assets/stage2-compact.png"><img width="20%" src="assets/stage2.png" alt="집필 · policy-research-kit · socsci-paper-kit"></picture></a><a href="https://github.com/parkjui92/fact-verify" title="검증·교정 · fact-verify"><picture><source media="(max-width: 980px)" srcset="assets/stage3-compact.png"><img width="20%" src="assets/stage3.png" alt="검증·교정 · fact-verify · paper-proofread"></picture></a><a href="https://github.com/parkjui92/lecture-slides" title="편집·공유 · lecture-slides"><picture><source media="(max-width: 980px)" srcset="assets/stage4-compact.png"><img width="20%" src="assets/stage4.png" alt="편집·공유 · lecture-slides · doc-figure"></picture></a></p>

[멀티에이전트 하네스](#멀티에이전트-하네스) · [에이전트 스킬](#에이전트-스킬) · [도구](#도구) · [데이터](#데이터)

## 멀티에이전트 하네스

조사·집필·검토를 나눠 맡는 Claude Code 플러그인입니다. 기술영향평가는 Codex에서도 쓸 수 있습니다.

| 작업 | 플러그인 |
|---|---|
| 정책연구보고서와 브리프 | [policy-research-kit](https://github.com/parkjui92/policy-research-kit) |
| 사회과학 논문과 심사 답변서 | [socsci-paper-kit](https://github.com/parkjui92/socsci-paper-kit) |
| 기술영향평가와 정책 대안 비교 | [technology-assessment](https://github.com/parkjui92/technology-assessment) |
| 예산안·결산 검산과 누락 쟁점 검토 | [budget-review-open](https://github.com/parkjui92/budget-review-open) |
| 연구개발계획서(제안서) 작성 | **비공개** · [이메일로 사용 요청](mailto:parkjui92@gmail.com?subject=%EC%97%B0%EA%B5%AC%EA%B0%9C%EB%B0%9C%EA%B3%84%ED%9A%8D%EC%84%9C%28%EC%A0%9C%EC%95%88%EC%84%9C%29%20%EC%9E%91%EC%84%B1%20%ED%95%98%EB%84%A4%EC%8A%A4%20%EC%82%AC%EC%9A%A9%20%EC%9A%94%EC%B2%AD) |

## 에이전트 스킬

| 필요한 작업 | 도구 |
|---|---|
| 인용한 자료를 찾아 발췌문과 원문 대조 | [fact-verify](https://github.com/parkjui92/fact-verify) |
| 한국어 원고 교정과 수정 사유 정리 | [paper-proofread](https://github.com/parkjui92/paper-proofread) |
| 보고서 작성 규칙 적용과 초안 점검 | [report-rules](https://github.com/parkjui92/report-rules) |
| 긴 보고서를 1~8쪽 브리프로 요약 | [report-to-brief](https://github.com/parkjui92/report-to-brief) |
| 기관 양식에 맞춰 새 문서 작성 | [form-tailor](https://github.com/parkjui92/form-tailor) |
| 보고서와 논문에 넣을 한글 도식 제작 | [doc-figure](https://github.com/parkjui92/doc-figure) |
| 브라우저에서 편집하는 강의 슬라이드 제작 | [lecture-slides](https://github.com/parkjui92/lecture-slides) |
| 정부 R&D 사업의 논리·성과지표·예산 검토 | [rnd-eval-skills](https://github.com/parkjui92/rnd-eval-skills) |

## 도구

| 필요한 작업 | 저장소 |
|---|---|
| 여러 논문을 비교하고 원문 근거 확인 | [literature-review](https://github.com/parkjui92/literature-review) |
| R&D 사업 논리모형과 성과지표 설계 점검 | [rnd-program-logic](https://github.com/parkjui92/rnd-program-logic) |
| 이중차분법 분석 설계 점검과 정책효과 추정 | [policy-did](https://github.com/parkjui92/policy-did) |
| 예산표의 단위를 맞추고 금액 변경 확인 | [won-diff](https://github.com/parkjui92/won-diff) |
| 내 컴퓨터에서 문서 속 민감정보 비식별화 | [deident](https://github.com/parkjui92/deident) |
| 연구 단계별 오픈소스 도구 찾기 | [awesome-research-stages](https://github.com/parkjui92/awesome-research-stages) |

## 데이터

| 자료 | 이용 방법 |
|---|---|
| [국무회의 안건과 모두말씀](https://github.com/parkjui92/korea-cabinet-stp) | [웹 검색과 CSV 내려받기](https://korea-cabinet-stp.parkjui92.workers.dev/) |
| [정부·지자체 정책연구용역](https://github.com/parkjui92/prism-db) | PRISM 자료를 API로 수집해 내 컴퓨터에서 검색 |
| [과학기술·R&D 통계](https://github.com/parkjui92/kr-sti-data) | KOSIS·NABOSTATS 통계를 직접 수집해 CSV로 저장 |
| [정부 R&D 지원 논문](https://github.com/parkjui92/kr-grant-trace) | 과제번호로 OpenAlex에서 논문을 조회해 CSV로 저장 |
| [AI 정책 쟁점 벤치마크](https://github.com/parkjui92/policy-benchmark) | AI가 예산안 검토에서 찾아낸 쟁점과 놓친 쟁점 비교 |

<details>
<summary><b>기술영향평가 시작하기</b> · Claude Code와 Codex</summary>

[technology-assessment 설치 안내](https://github.com/parkjui92/technology-assessment#설치)에 따라 플러그인을 추가한 뒤 의뢰서와 함께 요청하세요.

> 기술영향평가 의뢰서를 읽고 기술 범위와 평가 질문을 정리해 줘. 영향을 받는 집단별로 어떤 자료와 의견을 더 수집해야 할지도 알려 줘.

</details>

<details>
<summary>도구별 사용 예시와 검토 방법</summary>

- [보고서 요약문에서 원문까지 근거 추적](https://github.com/parkjui92/policy-research-kit/blob/main/docs/evidence-trace.md) · [주장과 근거 대조표](https://github.com/parkjui92/fact-verify/blob/main/references/ledger.md)
- [사업 논리모형 도식](https://github.com/parkjui92/rnd-program-logic/blob/main/examples/nano2020/out/logic_model.svg) · [수치 점검 방법](https://github.com/parkjui92/rnd-eval-skills/blob/main/docs/numeric-check.md)
- [비교군을 설정할 수 없는 경우](https://github.com/parkjui92/policy-did#같은-자료에-비교군이-없다면) · [과제번호와 논문 지원 내역 대조](https://github.com/parkjui92/kr-grant-trace/blob/main/docs/nano-case.md)

</details>

<details>
<summary><b>처음이라면</b> · Claude Code에서 한 문단 교정하기</summary>

터미널에서 아래 명령으로 [paper-proofread](https://github.com/parkjui92/paper-proofread#설치)를 설치합니다.

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/parkjui92/paper-proofread.git ~/.claude/skills/paper-proofread
```

Claude Code를 다시 열고 원고 한 문단을 붙여 넣은 뒤 “이 문단을 교정하고, 무엇을 왜 바꿨는지 표로 정리해 줘”라고 요청하세요.

</details>

## English

[Read the full profile in English](https://github.com/parkjui92/parkjui92/blob/main/README.en.md)

I’m Jui Park. I study **science and technology policy and AI** at Hanyang University’s Science and Technology Policy Institute and Step to Policy. My research focuses on public R&D programs in Korea and what AI systems miss when reviewing government budgets. I share the tools I build for [policy research](https://github.com/parkjui92/policy-research-kit), [academic writing](https://github.com/parkjui92/socsci-paper-kit), [technology assessment](https://github.com/parkjui92/technology-assessment) and [source verification](https://github.com/parkjui92/fact-verify).

**연구·협업 문의**　[parkjui92@gmail.com](mailto:parkjui92@gmail.com)<br>
사용 중 발견한 문제는 각 저장소의 Issues에 남겨 주세요. 데이터 이용 조건은 해당 저장소 안내를 확인해 주세요.
