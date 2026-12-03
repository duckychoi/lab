---
title: "3AGameFactory-GameBench — 게임 제작 전 공정을 단계별로 채점하는 벤치마크 (arXiv 2612.01413)"
type: source
domain: video-saas
tags: [video-saas, paper, benchmark, game-generation, coding-agent, asset-generation, harness, peking-university]
created: 2026-12-03
updated: 2026-12-03
sources: [https://huggingface.co/papers/2612.01413]
reliability: high
---

**논문**: arXiv 2612.01413v2 (published 2026-12-01) · 업보트 **51**(볼트 API 일치) · 12-03 페이지 2위 · 소속 Peking University · 저자 32명 · 코드 https://github.com/OpenDCAI/GameFactory-3A (**★1,569 · Apache-2.0 · Python 6.4MB + JS 1.0MB + C# 607KB + GDScript + CUDA — Unity/Unreal 에셋 포함** · [[3AGameFactory-Motion]] 과 같은 모노레포, 11-25 ★1,352 → +217/8일)

## 핵심 인사이트
> [!insight] 첫 전(全)공정 게임 벤치 — 참조 일관성이 최약 고리라는 정량 근거
> 게임 제작을 ① **화이트박스 구축** ② **독립 에셋 생성**(3D 객체 · 3D 장면 · 오디오 · 비디오 · 모션) ③ **플레이테스트·개선**의 3단계로 분해해 단계별 진단 + 최종 통합 게임을 평가. 4개 엔진(Unity · Unreal 등) 대상. **결론(초록 명시)**: "고품질 단독 에셋이 통합 성공을 보장하지 않는다" — 참조 이미지 일치가 병목.

> [!warning] 코딩 에이전트 서열 — Claude Code(Opus-5.5)가 전 단계 1위, 모델 간 격차는 하네스가 만든다
> **표 2(화이트박스, 하네스+모델)**: Claude Code/Opus-5.5 참조 일관성 **46.43** · 품질 77.11 · 플레이 가능성 100 / Codex/Astra 34.76 · 62.09 / Codex/Sol-6.1 27.26 · 58.02 / Kimi Code/K3 12.03 · 47.15 / **Zcode/GLM-5.3 4.17 · 27.43(최하)**. **표 8(개선, 13개 대형 과제 · 동일 Sol 초기 프로젝트)**: 디버깅 Opus 77.38 > Astra 66.67 > Sol 62.38 > GLM 54.29 > Kimi 43.06. **에셋**: 3D 장면 요구 일치 World Labs 63.89 vs Opus-5.5 코드 생성 13.89(표 4 — **4.6배 격차**), 효과음 15–16%대(표 5). **한계**: 표 11 — 화이트박스 품질 항목은 **29–44%만 판정 가능**(나머지 UNKNOWN), 사람-자동 판정 일치 32/40=80%(표 9). 사례 수는 초록·본문 "multiple" 표기뿐(개선 단계는 13과제).

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: "명세(참조 이미지) → 생성물" 일치율이 통합 품질을 가른다 — 영상 SaaS의 프롬프트↔결과 정합성 평가 축과 동형.
- **크리에이터 인사이트**: 에셋 단독 품질 ≠ 조립 성공 — 파이프라인 결합부(참조 일치)가 실제 병목.
- **워크플로우**: 화이트박스(구조) → 에셋(콘텐츠) → 플레이테스트(검증·개선)의 3단 진단 프레임 — 영상 자동화 워크플로우 설계에 이식 가능.
- **경쟁 우위 빈틈**: 전 공정 평가 벤치가 이제 존재 — "단계별 진단 리포트"를 제품 차별화로 쓸 여지.
- [[하네스-설계-축]]: 동일 모델을 다른 하네스에 얹으면 서열이 갈린다(Codex/Astra vs Codex/Sol) — 하네스·모델 쌍 단위 평가의 또 다른 실증.

## 관련 페이지
- [[3AGameFactory-Motion]] — 같은 GameFactory-3A 모노레포의 선행 논문(모션 생성)
- [[Peking-University]] · [[하네스-설계-축]] · [[복합지표-분해]] (UNKNOWN 비율 공개 = 측정 한계 명시)
- [[자기제한-명시]] — 판정 가능 비율 표 11 공개(긍정 사례)

## 원본
- 출처: https://huggingface.co/papers/2612.01413
- 확인 범위: HF papers API(업보트 51 · 저자 32 · githubRepo 일치) · arXiv 초록 전문 직접 판독(1,530자 — "multiple cases" 표기 확인) · 본문 표 2·4·5·8·9·11(수집기 12-03 판독) · GitHub 레포 실측(★1,569 · 언어 구성 · 라이선스) · **실행 0**
- 신뢰도: ⭐⭐⭐ (★1,569 · 판정 가능 비율과 사람-자동 일치율까지 공개)
