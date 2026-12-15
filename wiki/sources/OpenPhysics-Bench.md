---
title: "OpenPhysics-Bench — 자율 AI 연구의 물리 프론티어 측정(50과제 · 41 미해결)"
type: source
domain: ai-news
tags: [ai-news, hf-paper, benchmark, autonomous-research, physics, verification, agentic-science]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/papers/2612.18501, https://github.com/OpenRSI-Foundation/openphysics-bench]
reliability: high
---

**논문**: OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics · arXiv 2612.18501 · HF 업보트 **81**(수집기 72 → 볼트 API 재확인 81, 상승 중) · OpenRSI-Foundation · 코드 공개 github.com/OpenRSI-Foundation/openphysics-bench · HF API 초록 열람

## 핵심 인사이트
> [!insight] "최적해를 모를 때" 과학 진보를 측정하는 방법 — **프로그램 검증기로 기준선을 넘었는지만 묻는다**
> 물리 7개 하위분야 연구과제 50개(미해결 문제 41개 포함). 채점은 문헌 기준치 대비 "기준을 넘었는가"를 **프로그램 검증기**로 판정 — 심사관 모델 없음. 20개 모델-하니스 조합 × 1,200회 자율 연구(과제당 6시간). 결과(초록): 에이전트가 미해결 41개 중 **30개**에서 기준치 초과, **독립 검증된 신규 결과 35건** — 양자 오류정정 코드표 7개 항목 최적거리 확정 · 주기적 삼체 궤도 존재 증명 · 맥스웰 추측보다 평형점이 많은 양전하 5개 배치. 🏆 핵심 발견: **새로운 구성·최적화보다 엄밀한 증명·검증 계산에서 더 성공적** — "창의성"이 아니라 "검증 가능한 노동"에서 에이전트가 먼저 앞선다. [[OpenScience]] · [[Discovery-Certification-Protocol]] 계열의 벤치마크 버전.

> [!note] 배치 축과의 연결
> 검증기 중심 채점은 [[Self-Evolving-Agent-Harness]]의 "claim-audit" 체계와 볼트 판정 원칙([[인용-부호]] — 인용은 논의만 보증)과 같은 방향: **결론을 사람 심사가 아니라 프로그램이 닫는다.** harness2의 "정답 피드백 없이 대비로 합성"과 대칭 — 과학 버전은 기준선 존재가 검증기를 가능하게 한다.

> [!question] 미해결
> 과제당 6시간 예산의 비용·재현 좌표(모델 20종 목록)는 초록 범위 밖 — 레포에서 확인 필요. "독립 검증"의 검증 주체(누가)도 초록에 미명시.

## 도메인별 추출
- **신뢰도**: HF 업보트 81(12-15 1위권) · 코드 공개 · 초록 열람(1,391B). 본문 표 미판독.
- **즉시 활용**: NO — 벤치는 연구용. 단 "프로그램 검증기 채점" 패턴은 볼트 인제스트 판정에 이식 가능.
- **6개월 영향**: 자율 연구의 채점 단위가 "논문 통과"에서 "검증기 통과"로 이동하면, 벤치→실전 간극([[선발창-누락]])이 과학 영역에서 닫힌다.
- **대체 관계**: 범용 추론 벤치로 자율 연구 능력을 재던 관행을 도메인 특화 검증기로 대체.
- **허와 실**: 30/41은 "기준선 초과"이지 문제 해결이 아니다 — 초록이 기준선 대비 프레임을 정직하게 유지.
- **액션**: 레포에서 검증기 구현 1건 열람 → 볼트 claim-audit 체계와 대조.

## 관련 페이지
- [[OpenScience]] · [[Discovery-Certification-Protocol]] · [[SAEScientist-Bench]] — 자율 과학 계열
- [[Self-Evolving-Agent-Harness]] — claim-audit 동형 체계
- [[하니스-자기최적화]] — 같은 배치의 하니스 최적화
- [[OpenRSI-Foundation]] — 신설 엔티티

## 원본
- 출처: https://huggingface.co/papers/2612.18501
- 신뢰도: ⭐⭐⭐ (HF 업보트 81 · 코드 공개 · 초록 열람 — 본문 미판독)
