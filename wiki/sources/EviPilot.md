---
title: "EviPilot — 정적 시각 질문만으로 RL해도 도구를 쓰는 체화 에이전트 실행 능력이 오른다 (XPeng Robotics)"
type: source
domain: slam-3dgs
tags: [slam, robotics, embodied-agents, rl, vlm, tool-use, code-harness, arxiv]
created: 2026-12-06
updated: 2026-12-06
sources: [https://huggingface.co/papers/2612.05163]
reliability: medium
---

# EviPilot — arXiv 2612.05163

**URL**: https://huggingface.co/papers/2612.05163
**지표**: 업보트 38(12-04 페이지 8위 · 관측 2026-12-05T09:10Z) · arXiv 원제 *"From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training"* — EviPilot은 방법명 · 소속 **XPeng Robotics(xpeng-robotics)** · 저자 10명 · 코드 링크 없음(프로젝트 페이지만) · 게재 2026-12-03

## 핵심 인사이트
> [!insight] **시뮬레이터 롤아웃 없이 — 정적 VQA만으로 폐루프 체화 과제로 전이됐다**
> VLM에 **영속 Python 워크스페이스**(지각 · 공간 도구 조합 · 중간 결과 재사용)를 주고, SFT 콜드스타트 + 검증 가능한 정답 보상 RL로 학습 — **시뮬레이터 롤아웃 없이** 정적 시각 질문으로만 사후학습했는데 폐루프 체화 과제로 전이. "로봇 시뮬 환경 구축 비용이 병목"이라는 사실상 상식을 겨냥한 경로 증명. 자율주행 기업 XPeng의 로보틱스 조직이 첫 노크 — 자율주행 데이터 인프라를 체화 에이전트 학습에 재활용하는 방향성 신호.

> [!insight] **표 2·5·7 — 이기는 것과 지는 것을 모두 공개**
> **표 2(오프라인 12벤치 평균)**: 73.44 vs 같은 하네스의 기반 Qwen3.6-35B-A3B 62.40 · 하네스 없는 Direct GRPO 64.85 — 단 MindCube 84.95 < SpatialAxiom-35B 88.95 · Video-MME 76.15 ≈ Direct GRPO 76.19로 **전부 이기진 않음**. **표 5 VIGIL**: 50.5 vs 기반 39.5(VIGIL 전용 RL 추가 시 55.4 — 트레이드오프 공개), 상태 검증(SV)은 기반 하네스 없는 96.0보다 낮은 **92.8**. **표 7 EmbodiedBench**: EB-ALF 70.7(기반 61.3) · EB-HAB 63.7(53.3). 절제(w/o RL · w/o SFT)도 표에 공개 — [[자기제한-명시]] 긍정.

## 도메인별 추출 (slam-3dgs)
- **현재 SOTA**: 오프라인 12벤치 평균 73.44(같은 하네스 기반 대비 +11.04) — "정적 VQA → 체화 전이" 경로의 첫 대규모 근거 중 하나.
- **실시간 가능성**: 해당 없음(학습 방법).
- **카메라 파이프라인**: 정적 이미지 질문 입력 — 영상·포인트클라우드 아님. 영속 워크스페이스가 중간 결과를 저장·재사용.
- **응용 가능성**: "로봇 시뮬 없이 VQA 데이터로 도구 사용 정책 학습" — 시뮬 인프라 없이 체화 정책 실험을 시작할 수 있는 경로의 근거. 단 **코드 미공개라 재현은 대기** → [[선언된-구현체-공백]].
- **필수 레퍼런스**: 본 논문(표 2·5·7 + 절제 실험).

## 관련 페이지
- [[XPENG-AI]] — 소속 조직(로보틱스)
- [[임바디드-AI]] · [[월드모델]] — 체화 인접
- [[USDCraft]] — 같은 배치의 시뮬 에셋 생성(보완 관계: v2는 시뮬 환경이 있고, EviPilot은 시뮬 없이)
- [[선언된-구현체-공백]] — 코드 미공개 · 프로젝트 페이지만
- [[자기제한-명시]] — 지는 항목 표 공개
- [[slam-3dgs]]

## 원본
- 출처: https://huggingface.co/papers/2612.05163
- 검증: arXiv XML 실측 2026-12-06 — **원제 직접 확인**(*From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training* · 12-03 일치) · 본문 표 수치는 수집기 HTML 판독 인용 · 코드 미공개 확인
- 신뢰도: ⭐⭐ (본문 직접 판독 미실시 · 코드 미공개)
