# 박주이 · Jui Park

**과학기술정책과 정부 R&D 사업을 연구합니다.** 한양대학교 과학기술정책연구소와 정책한걸음에서 활동하고 있습니다.

사업이 목표로 삼은 변화를 성과지표가 제대로 포착하는지, 관측된 변화 중 어디까지를 정책의 효과로 해석할 수 있는지 살핍니다. 이 과정에서 만든 데이터와 분석 코드, AI를 활용한 근거 검토 절차를 공개합니다.

*I study science and technology policy and evaluate public R&D programs in Korea. I share research data, methods for assessing impact, and tools for tracing claims back to their sources.*

## 연구 사례

**기술이전 계약액을 실제 수입으로 볼 수 있을까?**

국가신약개발사업 예산 설명자료를 검토하다 보니 기술이전 계약액에 아직 받지 않은 단계별 기술료가 포함돼 있었습니다. 성과지표도 연간 실적에서 누적 실적으로 산정 방식이 바뀌어, 연도별 실적을 더한 값과 표에 적힌 누계가 일치하는지 대조했습니다. [검토 과정과 한계](https://github.com/parkjui92/rnd-eval-skills/blob/main/docs/field-test-20261122.md) · [합성 사례 15쌍의 판정표](https://github.com/parkjui92/rnd-eval-skills/blob/main/docs/numeric-check.md)

| 연구 질문 | 바로 볼 수 있는 자료 | 방법과 코드 |
|---|---|---|
| 사업 활동은 어떤 경로로 성과를 내는가? | [나노융합2020사업 논리모형](https://github.com/parkjui92/rnd-program-logic/blob/main/examples/nano2020/out/logic_model.svg) | [rnd-program-logic](https://github.com/parkjui92/rnd-program-logic) |
| 기관마다 정책 도입 시점이 다르면 누구와 비교할까? | [같은 자료에서 비교군을 없애 본 결과](https://github.com/parkjui92/policy-did#같은-자료에-비교군이-없다면) | [policy-did](https://github.com/parkjui92/policy-did) |
| 과제번호가 같으면 사업 성과로 셀 수 있을까? | [나노·소재기술개발 예산과 논문 두 편의 지원 내역 대조](https://github.com/parkjui92/kr-grant-trace/blob/main/docs/nano-case.md) | [kr-grant-trace](https://github.com/parkjui92/kr-grant-trace) |
| AI가 작성한 정책 브리프는 어떤 오류를 놓치는가? | [한 과제에서 사실 오류와 회의 활용도를 비교한 기록](https://github.com/parkjui92/policy-research-kit/blob/main/docs/model-guide.md) | [policy-research-kit](https://github.com/parkjui92/policy-research-kit) |

## 연구에 쓸 데이터와 도구

- **정책 의제** · [국무회의 상정 안건과 모두말씀](https://korea-cabinet-stp.parkjui92.workers.dev/)에서 같은 회차의 기록을 찾고, [PRISM](https://github.com/parkjui92/prism-db)에서 관련 정책연구용역을 검색합니다.
- **R&D 투자와 성과** · [과학기술 통계 수집](https://github.com/parkjui92/kr-sti-data), [예산표 금액 비교](https://github.com/parkjui92/won-diff), [과제번호로 지원 논문 추적](https://github.com/parkjui92/kr-grant-trace)에 씁니다.
- **문헌과 근거** · [논문별 비교표](https://github.com/parkjui92/deep-research-kit)를 만들고 [주장–근거 원장](https://github.com/parkjui92/fact-verify/blob/main/references/ledger.md)으로 발췌문을 원문과 대조합니다. [요약 문장에서 PDF 원문까지 추적하는 예제](https://github.com/parkjui92/policy-research-kit/blob/main/docs/evidence-trace.md)에는 연구자가 확인할 항목을 정리했습니다.
- **연구와 교육** · [사회과학 논문 설계·심사 대응](https://github.com/parkjui92/socsci-paper-kit)과 [수업용 기술영향평가](https://github.com/parkjui92/ta-kit)에서 작성과 검토를 다른 역할에 맡깁니다.

<details>
<summary>문서 작성과 강의에 쓰는 도구</summary>

- 연구 준비 · [단계별 오픈소스 도구](https://github.com/parkjui92/awesome-research-stages) · [문서 비식별화](https://github.com/parkjui92/deident)
- 집필과 교정 · [보고서 작성 규칙](https://github.com/parkjui92/report-rules) · [한국어 교정](https://github.com/parkjui92/paper-proofread) · [정책 브리프 요약](https://github.com/parkjui92/report-to-brief)
- 편집과 강의 · [기관 양식 적용](https://github.com/parkjui92/form-tailor) · [삽도 제작](https://github.com/parkjui92/doc-figure) · [강의자료 제작](https://github.com/parkjui92/lecture-deck-kit)

</details>

**연구·협업 문의** · [parkjui92@gmail.com](mailto:parkjui92@gmail.com)

도구 사용 중 발견한 문제는 해당 저장소의 Issues에 남겨 주세요.
