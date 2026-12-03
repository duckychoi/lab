---
title: "DriveBlox — 코드로 정의한 블록 월드로 주행 영상 생성 + 인스턴스 단위 KV 캐시 (arXiv 2612.04169)"
type: source
domain: video-saas
tags: [video-saas, paper, driving-simulation, video-generation, blocks-world, kv-cache, agent, identity-consistency, university-of-michigan]
created: 2026-12-03
updated: 2026-12-03
sources: [https://huggingface.co/papers/2612.04169]
reliability: medium
---

**논문**: arXiv 2612.04169v1 (published 2026-12-02) · 업보트 **38**(볼트 API 일치) · 12-03 페이지 5위 · 소속 University of Michigan(HF 표기) · 저자 7명(Seungryong Kim 포함 — KAIST cvlab과 계열) · 프로젝트 https://minseop-kwak.github.io/DriveBlox/ · 코드 https://github.com/minseop-kwak/DriveBlox (**★12 · MIT 선언 · `languages`={} = 코드 0 · created 11-02 = 논문 1개월 전**) · 논문 라이선스 **CC BY-NC-ND 4.0**

## 핵심 인사이트
> [!insight] 장면을 "코드로 기술"하면 정적 세계·자차 궤적·인스턴스 정체성까지 조건이 된다
> 기성 인식 모델(DA3 · WildDet3D · SAM 3 · Mask2Former 등 — **학습 없이 도구로 사용**)을 쓰는 코딩 에이전트가 단일 영상에서 차량·건물·차선·보행자를 **블록 프로그램**으로 재구성 → 그 코드형 세계가 정적 세계 + 자차 궤적을 명시적으로 조건화하는 주행 영상 생성기. 재등장 차량은 **가장 잘 보였던 시점의 토큰을 캐시**해 재삽입하는 **인스턴스 단위 KV 캐시** — 프레임 단위 캐시보다 훨씬 적은 토큰만 attend.

> [!warning] 지는 행 — 영상 품질 지표는 진다, 입력 조건도 불균형
> **표 1(nuScenes val 111장면 · 15초)**: R@0.5 **84.9**(MagicDrive-V2 75.6 · Panacea 50.8) · 자차 ATE **4.50 m**(MagicDrive-V2 9.29 · DreamForge 6.03). **지는 행**: FVD **236.7 > MagicDrive-V2 228.4**, FID **25.43 > Panacea 12.93**, 헤딩 오차 **1.91° > Panacea 1.52°**. 🔴 **입력 불균형**: DriveBlox는 실제 첫 프레임을 받고 MagicDrive-V2는 받지 않음 — **입력 맞춘 비교는 별도(부록 표 A20)**로 제공. **반사실(스핀아웃 등 20장면)**: mIoU 0.791 · R@0.5 98.1. **메모리 이식 실험(표 4)**: Wan2.1-VACE에 인스턴스 메모리만 이식 → 보행자 ReID Top-1 **38.5 → 53.8%** · 얼굴 ArcFace 0.256 → 0.347. **부록 F 한계 자인**: 시야를 완전히 벗어났다 다른 ID로 돌아오면 정체성 보존 불가. 표 A6: 블록 구축 에이전트 vs Blender 에셋 에이전트 = 입력 토큰 0.98M vs 1.60M · 11.6분 vs 23.7분.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: "장면 DSL → 렌더" 축의 실증 — [[Generative-Renderers]] 가 정리한 '명세 충실 렌더링' 이동의 주행 도메인 구현. 내 SaaS의 장면 제어 DSL 설계 참고.
- **크리에이터 인사이트**: 사용자가 원하는 것 = "특정 차량이 뒤에서 다시 나타났을 때 같은 차일 것" — 정체성 일관성(ReID +15.3%p)이 통제 가능성 다음의 니즈.
- **워크플로우**: 인식(기성 모델) → 코드 재구성(에이전트) → 조건화(정적 세계+궤적) → 생성 — end-to-end 자동화의 화면 없는 선례.
- **디자인 레퍼런스**: 인스턴스 단위 KV 캐시 — [[에이전트-메모리-레이어]] 의 "KV/외부 저장" 축과 동형 구조가 영상 생성에서 재발명된 교차 사례.
- **경쟁 우위 빈틈**: 반사실 시나리오(스핀아웃) 생성 R@0.5 98.1 — 시뮬레이터용 "일어나지 않은 장면" 합성 시장.

## 관련 페이지
- [[University-of-Michigan]] (신설) · [[KAIST]] (저자 계열) · [[Generative-Renderers]] (명세 충실 렌더링)
- [[에이전트-메모리-레이어]] — 인스턴스 단위 KV 캐시의 교차 도메인 사례
- [[선언된-구현체-공백]] — "선언+공백"형(★12 · 코드 0) · [[Quartet4D]] — 같은 배치 4D/공간 축
- [[자기제한-명시]] — 부록 F 한계 + 입력 맞춘 비교표 A20 별도 제공(긍정 사례 확정)

## 원본
- 출처: https://huggingface.co/papers/2612.04169
- 확인 범위: HF papers API(업보트 38 · 저자 7 · githubRepo · projectPage 일치) · arXiv 초록 전문 직접 판독(1,317자 — "most accurate instance placement … with competitive visual quality" 한정 원문 확인) · 본문 표 1·2·4·A6 + 부록 F(수집기 12-03 판독) · GitHub 레포 실측(★12 · languages={} · 라이선스) · **실행 0**
- 신뢰도: ⭐⭐ (코드 0 · 논문 CC BY-NC-ND — 상업 재이용 불가 · 표 수치 전수 공개)
