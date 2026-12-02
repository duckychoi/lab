---
title: "MeT — ViT에 계층형 순환 메모리를 내장한 인과 스트리밍 비디오 백본 (arXiv 2611.37432)"
type: source
domain: ai-news
tags: [ai-news, arxiv, video-memory, recurrent-state, edge-ai, action-recognition]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2611.37432]
reliability: medium
---

**HF 업보트**: 41(볼트 12-02 실측 — 수집기 12-01 보고 87과 대차, 아래 [!warning]) · 코드 [[hustvl]]/MeT ★59(12-02 실측) · 게재 2026-11-27

## 핵심 인사이트
> [!insight] KV 캐시 대신 "고정 크기 순환 상태" — 메모리 용량을 입력 길이와 무관하게 만들고, 그 대가를 지연(+53%)으로 지불한다는 것이 본문 표로 드러남
> ViT 블록 사이에 공간 특징으로 갱신되는 GRU형 순환 상태를 넣고 잔차로 되돌려, 스트리밍 영상에서 상태 크기가 고정된 비디오 백본을 만든다. 메모리 폭(은닉 차원)을 백본과 별도 스케일링 축으로 분리(3개 모델 크기 × 15개 용량 구성) — "더 큰 메모리"가 "더 큰 모델"과 독립된 선택지가 된다.

## 도메인별 추출 (ai-news)
- **신뢰도**: HF papers 업보트 41 · GitHub ★59 · HUST Vision Lab. 본문 표 5 · 6 수치는 수집기 arXiv HTML 열람, 볼트 arXiv 재판독 0건.
- **즉시 활용**: NO — 연구 코드 · 가중치 단계, 사전학습 데이터 규모와 서빙 스택 미확인.
- **허와 실**: THUMOS14 mAP 49.22(MeT-Large · ViT-Large 42.53 · TRecViT-Large 46.94 · CMeRT 45.85), SSv2 Top-1 58.48(ViT-Large 31.57 · TRecViT-Large 54.31). MeT-Small(25.9M)도 SSv2 55.66으로 TRecViT-Large를 넘음 — 소형 모델에서 효과가 더 선명. TRecViT-Large 대비 지속 상태 77.46 → 5.66 MB(−92.7%), 지연 18.46 → 6.18 ms/frame(≈3.0×). **실은** 같은 크기 ViT-Large 대비 파라미터 +58.8M(+19%) · GFLOPs +20.3(+16%) · 지연 4.04 → 6.18 ms(**+53%**) — 초록은 "comparable parameter counts, GFLOPs, GPU peak"만 나열.
- **6개월 영향력**: 스트리밍 동작 인식(무한 길이 영상에서 메모리 상한 고정)이 필요한 엣지 파이프라인의 백본 후보 목록에 추가. 평가는 THUMOS14 · SSv2 두 데이터셋뿐, 비교군은 인과(프레임 단위) 설정 위주라 non-causal SOTA와 직접 비교 불가.
- **대체 관계**: [[AttentionSink]] 계열 "KV 관리로 긴 영상" 접근과 대비 — MeT는 아키텍처 차원에서 상태 자체를 갈아치움.
- **액션**: star. 엣지 스트리밍 인식 실무에 들어올 때 재평가.

> [!warning] 수집기 관측 오류 가능성 — 업보트 87 → 41
> 업보트는 투표 취소로도 감소 가능한 값이지만 1일 −46(−53%)은 취소로 설명하기 이례적. 수집기 12-01 보고 87 ↔ 볼트 12-02 실측 41 — 12-01 관측 시점의 값 오류 가능성이 더 높다. 볼트 실측 41을 정본으로 기록. 제목도 상이: 수집기 "MeT(Memory Transformer)" ↔ HF API "Native Scalable Memory Models with Transformers"(12-02 실측 — arXiv API는 2611.37432 직접 조회 불응, 어느 쪽이 정식 제목인지 미확정).

> [!question] [[자기제한-명시]] 반대 사례 성립 — 초록 선택적 비교
> 초록이 지연 +53%만 생략하고 comparable 축 3개를 나열한 것은 12-02 볼트 판정에서 반대 사례로 성립. 본문 표 5는 정직하게 지는 행을 기록 — "초록 vs 본문" 격차 유형.

## 관련 페이지
- [[hustvl]] · [[자기제한-명시]] · [[AttentionSink]] · [[EmbodiedExploreGym]] (기억·상태추적 축 관련성) · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.37432 · 코드 https://github.com/hustvl/MeT
- 확인 범위: HF papers API(업보트 · 제목) · GitHub API(★) 12-02 실측 / 본문 표 5·6 수치는 수집기 arXiv HTML 열람(볼트 미검증)
- 신뢰도: ⭐⭐⭐ (up 41 · ★59)
