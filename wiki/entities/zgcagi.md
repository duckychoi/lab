---
title: zgcagi — Harness-RSI 저자 · 주장-증거 감사 루브릭을 배포한 주체
type: entity
domain: ai-news
tags: [entity, github, harness, rsi, claim-audit, survey]
created: 2026-10-16
updated: 2026-12-09
sources: [Self-Evolving-Agent-Harness.md, Recurloop.md, ZGCM-1.5.md]
reliability: medium
---

# zgcagi

**GitHub**: https://github.com/zgcagi/Harness-RSI — ★**19** · 레포 **29,619 KB**
**설명(원문)**: *"Harness self-evolution: update targets, theory, evaluation, and reported evidence. **Bilingual reading list and project website.**"*
**논문**: [[Self-Evolving-Agent-Harness]] (arXiv 2610.18813 · HF 업보트 **84** · 66페이지 이론·서베이)

> [!insight] 왜 볼트가 이 주체를 엔티티로 등재하는가
> 🏆 **스타 19개 레포가 금일 배치에서 볼트에 가장 직접적인 외부 교정 자료를 제공했다.** `data/claim-audit.tsv`(195,849 B · **100개 연구 4축 판정**) + `claim-audit-rubric.md`(34,255 B) 는 **볼트가 15배치에 걸쳐 자체 규약으로 세운 판정 체계와 1:1 대응한다**(`U`=입수 불가 / `X`를 비율 분모에서 제외 / `scope` 별도 레이어).
> 🎯 **스타 수가 자료 가치를 나타내지 않는 사례 1호다** → [[관심-검증-역상관]].

## 볼트 확보 수치 (2026-10-16)

- 감사 대상 **100개 연구** · `scope` in **95** / out **5**
- 충족율(분모 98, `X` 2건 제외): selection **43.9%** · **activation 10.2%** · **attribution 10.2%** · improvement **58.2%**
- `data/` 총 ≈ **509 KB**: `reported-evidence.json` 227,776 B · `claim-audit.tsv` 195,849 B · `claim-audit-rubric.md` 34,255 B · `taxonomy.json` 29,057 B · `fig02-growth-ledger.tsv` 13,496 B(162행) · `claim-audit-secondary.tsv` 5,102 B · `source-snapshot.json` 3,671 B

> [!action] 당장 할 것
> `claim-audit.tsv` 의 `key`·`headline`·`basis`·`scope_note` 를 볼트 동일 문헌 판정과 교차 대조한다 — **볼트가 처음 갖는 외부 정답지**다.

## 관련 페이지
- [[Self-Evolving-Agent-Harness]] · [[하네스-설계-축]] · [[RSI-프레이밍]] · [[관심-검증-역상관]] · [[구조적-영값]] · [[비매칭-비교]] · [[요약자와-판정자-분리]] · [[오류본문-계량]]

## 🔄 2026-12-05 — 🆕 [[Recurloop]] (arXiv 2612.03907 · 업보트 44) — 조직 2번째 소스, 축이 "감사"에서 "아키텍처"로
- Recurloop Transformer(113M–1.3B · 코드·모델·데이터 공개 명시 ★3) — 층 반복+토큰 간 상태 전달 결합. 동일 FLOP 기준 우위(10과제 평균 55.65 > Qwen3.5-2B 53.60) · 🔴 학습 처리량 표준의 1/7(8.2k vs 57.2k tok/s).
- 🎯 **10-16의 "감사·루브릭 배포 주체"에서 12-05의 "아키텍처 연구 조직"으로** — 같은 조직이 벤치 문화와 모델 연구를 둘 다 출하. 볼트 등록 기준(기관급)에 첫 재관측이 생긴 엔티티.

## 🔄 2026-12-09 — 🆕 [[ZGCM-1.5]] (arXiv 2612.09708 · 업보트 64 · HF 데일리 1위 · 27B) — 조직 3번째 소스, 축 "감사 → 아키텍처 → 사후학습 모델"
- Qwen3.8-27B 베이스 · **Environment-Task RSI**: 공개 벤치로 약점 진단 → 모델 실패를 새 실행 가능 과제·환경으로 전환 → 검증된 성공 궤적 수집을 사후학습 반복. 초록 주장: 분포 내 Ornith-1.5-122B · Nex-N2.5-397B 상회, 분포 밖(ALE · OfficeQA-Pro V2) GLM-5.2 경쟁적, 학습 3.23배 · MXFP4 추론 3.16배. 🔴 초록만 확인 · 표 미판독(수집기·볼트 공통).
- 🏆 **[[자기제한-명시]] 선언형 긍정**: "벤치 점수 상승이 더 긴 추론 · 중복 도구 호출 · 컨텍스트 소진 전 미완료라는 사용성 저하와 함께 옴"을 초록에서 직접 고지 — 벤치 최적화의 대가를 정량적 정성 항목으로 선언. 가중치·데이터·환경·코드 전면 공개.
- 🎯 **RSI 축 3각화 완성**: 이 조직 하나가 감사(10-16 Harness-RSI 루브릭) · 아키텍처(12-05 Recurloop) · 실천(12-09 ZGCM-1.5 사후학습)을 전부 보유 — 볼트가 [[RSI-프레이밍]]을 3각도로 관측하는 유일 엔티티. 🔴 정량 수치는 전부 초록 자기 보고, 제3자 재현 미확인.
