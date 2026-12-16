---
title: "JiT-World — 사용자가 가는 곳마다 실시간 생성되는 탐험형 월드모델(Tencent ARC · 에이전트가 월드를 짓는다)"
type: source
domain: slam-3dgs
tags: [slam, world-model, agent, streaming-video, tencent-arc, 3d-boxes, just-in-time]
created: 2026-12-16
updated: 2026-12-16
sources: [https://huggingface.co/papers/2612.22951, https://github.com/TencentARC/JiT-World]
reliability: low
---

**논문**: arXiv 2612.22951 "Just-in-Time Worlds: An Agentic World Model That Grows Where You Go" · Tencent ARC · 업보트 **51**(볼트 HF API 재확인 일치) · 게재 2026-12-14 · 코드: TencentARC/JiT-World

## 핵심 인사이트
> [!insight] 월드모델의 주체가 모델에서 "코딩 에이전트"로 — 필요할 때 3D 박스와 NPC 프로그램을 짓고, 엔진이 2D로 투영, 영상 모델이 그린다
> 파이프라인: **코딩 에이전트가 3D 박스와 NPC 행동 프로그램을 필요할 때 생성** → 월드 엔진이 사용자 카메라 기준 2D 박스로 투영 → **스트리밍 비디오 모델이 "2D 박스 + 카메라 자세로 검색한 과거 클립"을 조건으로 다음 클립 생성**. 2D 박스는 일반 영상에서 추적 가능하므로 **3D 주석·재구성 없이 학습**. 시야 밖 동적 변화·NPC 상호작용의 지속을 단일 세계에서 구현했다고 주장. "Just-in-Time"이라는 이름은 12-16 배치가 [[360-JEPA]]와 함께 기하·월드 축에서 공유하는 "필요할 때 만든다" 철학([[JIT-Agent]] 하네스 즉석 생성과 어휘 공유 — 다른 대상).

> [!warning] 초록에 정량 수치 0건 — "구현했다"의 크기를 모른다
> 초록에 수치 없음(수집기·볼트 공통 확인). 시각 품질·시간 일관성·NPC 지속성 전부 미측정 상태. 코드 레포 실재성은 후속 배치 검증 필요([[선언된-구현체-공백]] — 레포 생성일 ↔ 게재일 대조 미실시).

## 도메인별 추출 (slam-3dgs 템플릿)
- **현재 SOTA**: 비교 수치 없음 — 신규 과제(무한 탐험형 월드) 자체 정의 단계.
- **실시간 가능성**: "실시간 생성"이 표방이나 지연·해상도 수치 0. 스트리밍 클립 생성 구조상 첫 클립 지연이 핵심 변수.
- **카메라 파이프라인**: 3D 박스 → 카메라 포즈 기준 2D 투영 → 과거 클립 검색 조건. 3D 재구성 없이 2D 추적으로 학습하는 "기하의 경량화"가 구조적 기여.
- **응용 가능성**: 영상 SaaS의 무한 배경·NPC 상호작용 콘텐츠 생성과 직결 — [[video-saas]] 월드 생성 축으로 이식 검토. 에이전트가 콘텐츠(월드 요소)를 생성하는 분업 구조는 12-16 배치 축과 정합.
- **필수 레퍼런스**: [[월드모델]] · [[Diffusion-월드모델]] · [[le-wam]] — 월드 액션 모델 계보와 대조(TouchAtlas는 느린 예측+빠른 보정 계층).

## 관련 페이지
- [[월드모델]] — 갱신: "에이전트 생성 월드" 칸 신설
- [[JIT-Agent]] — "just-in-time" 어휘 공유(하네스 생성 ↔ 월드 생성)
- [[360-JEPA]] — 같은 배치 기하 자기지도 축
- [[Touch-in-the-Loop]] — 같은 배치 월드 액션(촉각 계층)
- [[Echo-RoboWorld]] — 12-14 로보틱스 월드(혼합 비율)와의 좌표

## 원본
- 출처: https://huggingface.co/papers/2612.22951 (arXiv 2612.22951 · 코드 TencentARC/JiT-World)
- 신뢰도: ⭐⭐ (업보트 51 · 초록 수치 0건 · 본문 미판독 — low)
