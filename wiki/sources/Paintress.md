---
title: "Paintress(Eidetic Code World Model) — 실행 코드 기하 프록시 + 3D 가우시안 외관 메모리 월드모델 (arXiv 2611.28878)"
type: source
domain: slam-3dgs
tags: [slam-3dgs, 3dgs, world-model, generative, consistency, arxiv]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2611.28878]
reliability: medium
---

**HF 업보트**: 60(볼트 12-02 실측 — 수집기 12-01 보고 72와 대차, 아래 [!warning]) · 코드 Gabrielinger/Eidetic-Code-World-Model ★1(12-02 GitHub API 실측 — 수집기 "코드 링크 없음" 보고 정정, HF githubRepo 필드 존재 확인) · 소속 중국과학원 자동화연구소(CASIA · 볼트 엔티티 미설립) · 게재 2026-11-21

## 핵심 인사이트
> [!insight] "다시 돌아와도 같은 모습"은 생성 품질 문제가 아니라 기억 쓰기/읽기 문제다
> 실행 가능한 코드 기하 프록시가 구조·가시성을 강제하고, 생성 프레임을 같은 좌표계의 3D 가우시안 맵에 신뢰도 게이트로 기록. 읽을 때는 복제본을 전체 관측으로 재정제해 생성 조건으로 사용 — 쓰기/읽기 분리 구조가 재방문 일관성의 핵심.

## 도메인별 추출 (slam-3dgs)
- **현재 SOTA(자기 벤치 기준)**: 함께 공개한 Expedition-33 벤치(정적 장면 11개 · 경로군 5개 · 부재 15/30/60초 · 시스템당 165설정)에서 ROI-LPIPS 0.1220(CWM 0.2731 · Lyra 2.0 0.2673 · HY-WorldPlay 0.1810), 디테일 유지 D 52.12%(CWM 10.91% · AgentGarten 11.52%), PSNR 24.35 dB, 부재 구간 추정 가능 비율 100%(AgentGarten 68.48% · CWM 44.85%).
- **지는 행**: 재방문 화질(표 5)에서 선명도 81.82 < Alaya-EVOKE 82.42, 아티팩트 없음(Clean) 78.79 < Alaya-EVOKE 80.00 — 기억 유지가 아니라 순수 화질 축에서는 1위 아님.
- **실시간 가능성**: 미공개(추론 속도 수치 0건) — 코드 ★1로 구현 재현 사례도 없음.
- **응용 가능성**: 게임 · 가상 촬영에서 장소 재방문 일관성이 필요한 월드모델 설계 레퍼런스. 3DGS 맵을 "외관 메모리"로 쓰는 발상은 [[3DGS]] 파이프라인과 직결.
- **필수 레퍼런스**: [[Alaya-EVOKE]](화질 축 경쟁자 · 볼트 보유) · [[AgentGarten]] · [[Diffusion-월드모델]]

> [!warning] 이해관계 · 범위 한계
> 벤치(Expedition-33)와 모델 제작자가 동일 — 자기 벤치 자기 1위 구조. 정적 장면 11개만 평가(동적 물체 없음). 코드 ★1 — 외부 재현 검증 0.

> [!warning] 수집기 보고 정정 2건 (12-02 볼트 실측)
> ① 업보트: 수집기 72 → 볼트 실측 60. 투표 취소로도 감소 가능하나 1일 −12는 설명이 어려운 폭 — 12-01 관측 오류 가능성, 볼트 실측 60을 정본으로 기록. ② "코드 링크 없음(HF githubRepo null)" → GitHub API에서 Gabrielinger/Eidetic-Code-World-Model 실존 확인(★1 · 설명란 없음). 수치·표 내용은 수집기 열람을 유지하되 존재 축은 볼트 실측 우선.

## 관련 페이지
- [[Alaya-EVOKE]] · [[AgentGarten]] · [[3DGS]] · [[Diffusion-월드모델]] · [[slam-3dgs]]

## 원본
- 출처: https://huggingface.co/papers/2611.28878 · 코드 https://github.com/Gabrielinger/Eidetic-Code-World-Model
- 확인 범위: HF papers API(업보트 · githubRepo) · GitHub API(레포 실존 · ★) 12-02 실측 / 본문 표 3–5는 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 60 · 코드 ★1)
