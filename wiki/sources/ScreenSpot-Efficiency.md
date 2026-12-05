---
title: ScreenSpot-Efficiency (SS-E) — GUI 그라운딩을 "정확도 × 사람 대비 시간"으로 다시 재는 벤치
type: source
domain: ai-news
tags: [ai-news, benchmark, gui-agent, grounding, efficiency, human-reference, gpu-dependency]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/papers/2611.41659]
reliability: medium
---

# ScreenSpot-Efficiency (SS-E) — arXiv 2611.41659

**URL**: https://huggingface.co/papers/2611.41659 (논문 제목: *"Time to Ground: Can GUI Grounding Match Human Efficiency?"* — 볼트 arXiv XML 확인)
**지표**: 업보트 83(12-04 페이지 1위) · 소속 **OpenDataLab** · 코드 https://github.com/DANG-ai/ScreenSpot-Efficiency-Code(★15) · 게재 2026-11-30

## 핵심 인사이트
> [!insight] **같은 모델이 GPU를 바꾸면 효율 순위가 바뀐다 — 벤치 표에 "하드웨어 열"이 필수가 된 시대**
> UI-Venus-1.5-8B는 RTX 5090에서 H-GATE 36.0이지만 **RTX 3090에선 6.44초로 21.2** ([[복합지표-분해]]가 "지표 구성"을 갈랐다면 이건 **"측정 하드웨어"**가 순위를 뒤집는 사례). 최고 모델 Qwen3.5-397B-A17B(H200)도 정확도 42.2% · H-GATE 43.0 — **사람(정확도 99.0% · 평균 2.35초 · H-GATE 66.2)에 한참 못 미친다**. 반면 쉬운 ScreenSpot-v2에선 모델이 사람을 넘는다(ScaleCUA-7B 73.8 > 66.7) ⇒ ⚖️ **벤치 난이도가 "에이전트가 사람을 이기는가"의 답을 결정한다** — "AI가 사람 초과"는 단일 문장이 될 수 없다.

## 도메인별 추출 (ai-news)
- **신뢰도**: 9,160과제(36 시나리오 · 6 OS · 238 앱) 전부에 **사람 전문가 완료 시간 주석** — 일상 그라운딩 56% + **시간 민감 그라운딩 44%**(광고 스킵 · 캐러셀 · 만료 전 실행취소). 기존 벤치 4종에도 사람 시간을 소급 주석. 본문 표 수치는 수집기 HTML 판독 인용(볼트는 초록 XML 확인) → ⭐⭐
- **측정 설계**: **H-GATE** = 정확도와 지연을 함께 보는 지표. ⚠️ **구조적 주의 — 사람이 66 근처로 고정되는 구조**라 절대 점수 해석에 주의(정의는 본문 수식 확인 필요 — 볼트 미판독).
- **즉시 활용**: GUI 에이전트 선택 시 **배포 GPU 기준 지연 포함 비교표**로 활용 가능 — 볼트의 크론/브라우저 자동화 워크플로에서 모델 선정 근거.
- **6개월 영향력**: "추론 확장(줌·크로핑)이 정확도를 올리는" 관행에 반하는 결과 — 초록: 추론 확장·줌은 대체로 **효율을 낮춘다**. 시각 토큰 예산을 적당히 줄이면 일부 모델 효율 개선. 정확도-only 리더보드의 시대가 끝나는 중.

> [!note] 이상 관측 1건
> 72B OpenCUA는 VisualWebBench 정확도 **11.4%로 붕괴**(7B는 91.5%) — 스케일업이 특정 벤치에서 역효과인 사례(원인 볼트 미판독).

## 관련 페이지
- [[UI-Venus-2]] — 표에 등장하는 모델 계열(볼트 보유)
- [[OpenDataLab]] — 소속 조직
- [[복합지표-분해]] · [[비매칭-비교]] · [[배수-조건분산]] — 하드웨어·난이도에 따른 순위 역전
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.41659
- 검증: arXiv XML 제목·게재일 실측(2026-12-05 — "Time to Ground: Can GUI Grounding Match Human Efficiency?" · 11-30 일치) · 본문 표 수치는 수집기 HTML 판독 인용
- 신뢰도: ⭐⭐ (과제 규모·사람 주석은 우수 · H-GATE 정의 미판독 · 표 수치 수집기 인용)
