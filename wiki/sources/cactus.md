---
title: "cactus — 소비자 기기 온디바이스 추론 파이썬 패키지(pip 설치 한 줄 · 도구 호출/구조화 추출/7개 언어 전사/이미지 설명 통합 · Apple Silicon MLX 서버 · 텔레메트리 기본 수집, Cactus-Compute)"
type: source
domain: local-llm
tags: [local-llm, ai-news, on-device, edge-ai, slm, pip-package, transcription, tool-calling, mlx, telemetry]
created: 2026-12-09
updated: 2026-12-09
sources: [https://github.com/cactus-compute/cactus]
reliability: medium
---

# cactus — ★15,302

**URL**: https://github.com/cactus-compute/cactus
**지표**: ★15,302(12-09 볼트 GitHub API 실측 · 수집기 12-09 15,302 — **정확 일치 · 대차 없음**) · 오늘 +66(Trending Python) · Apache-2.0 · 생성 2026-02-24 · 마지막 push 2026-11-29

## 핵심 인사이트
> [!insight] **"온디바이스 추론을 '모델 찾기→양자화→바인딩'의 3단 작업에서 `pip install` 한 줄로 압축한 통합 패키지 — 로컬 LLM 배포의 마지막 마찰(모델 조달)을 제품화"**
> `pip install cactus-compute` 하나로 소비자 기기에서 **도구 호출 · 구조화 추출(Needle 3) · 7개 언어 전사 + 단어 타임스탬프(Whistle) · 이미지 설명(Mirage)** 을 실행하는 파이썬 패키지(수집기 판독). Apple Silicon에서는 `cactus-mlx`로 Nemotron-H CQ 체크포인트 실행 + **OpenAI 호환 서버**까지 제공 — 온디바이스 앱이 기존 OpenAI 클라이언트 코드를 그대로 재사용할 수 있는 표준 인터페이스 채택. 탑재 모델 구성이 의미심장하다: **이미지 설명은 볼트 보유 [[mirage]]와 동일 모델** — 12-07에 [[Cactus-Compute]] 엔티티가 mirage 배포 조직으로 등재됐는데, 이 레포가 그 조직의 **배포 주체로서의 정체**(모델 제작 → 통합 런타임 패키징)를 확인시켜 준다. [[mirage]]의 dl:♥ 256:1 역전(12-07 관측)의 원인 가설이던 **"런타임 번들에 모델 다운로드가 묶였다"** 시나리오의 실체가 바로 이 레포일 가능성 — cactus 사용자가 mirage를 자동으로 끌어쓰면 HF 다운로드 수가 조직의 런타임 성장에 종속된다.
> [[Strata]](원클릭 추론 엔진+팩)·[[basalt]]와 같은 축의 소비자 버전: Strata가 데스크톱 GPU 대형 MoE라면 cactus는 **모바일/엣지·멀티모달 기능(전사·이미지) 포함**이 차별점.

> [!warning] "Sub-50mb"는 설명 문구 · 성능 수치 0 · 텔레메트리 기본 수집
> "Sub-50mb"는 **레포 설명 문구**이며 README에 성능 · 지연 수치는 없음(수집기 확인 — 미검증 마케팅 문구). 더 중요한 발견: **익명 사용 통계가 기본 수집**되고(`CACTUS_TELEMETRY=0`으로 해제) 온디바이스를 팔면서 **원격 텔레메트리가 기본값**인 아이러니 — "데이터가 기기를 떠나지 않는다"는 온디바이스의 핵심 판매점이 도구 계층에서 예외다. 도입 시 해제 플래그 기재 필수.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 설치 난이도는 최저(`pip install cactus-compute`) — 소비자 기기 대상이므로 지연시간·하드웨어 요구 수치가 없는 것이 최대 공백. "Sub-50mb"가 모델 크기인지 런타임인지조차 불명확. **실배포 판단은 볼트 스모크 전까지 보류** — 다만 기능 조합(전사+도구 호출+이미지)이 스마트폰 앱 내장 AI의 표준 요구와 정확히 일치하므로 목적 적합성은 높음.
- **메모리/아키텍처**: RAG·KV 레이어가 아니라 **멀티모달 태스크 번들링** 축 — Needle(구조화 추출)·Whistle(전사)·Mirage(이미지)를 단일 패키지로. Apple Silicon은 MLX 런타임(cactus-mlx) + OpenAI 호환 서버로 분리.
- **볼트 적용**: [[mirage]] 파이프라인의 정식 실행 경로 후보 — 지금은 mirage를 직접 HF에서 받아 쓰는 형태인데, cactus로 돌리면 동일 모델이 패키지 관리 아래 들어간다. **[[임바디드-AI]]** 축(기기 내장)에서 전사·이미지 설명 기능이 필요한 워크플로우의 후보 도구.
- **트레이드오프**: 편의성(한 줄 설치 · 멀티태스크) ↔ 검증 공백(성능 수치 0) · 프라이버시(텔레메트리 기본 ON) · 패키지 종속(모델 조달이 cactus 버전에 묶임 — mirage를 직접 받는 것 대비 제어권 하락). 수치 없이는 성능 vs 직접 추론(llama.cpp·MLX 직접) 비교 자체가 불가.
- **오픈소스 구현체**: 본체 https://github.com/cactus-compute/cactus(Apache-2.0 · ★15,302) · push 2026-11-29(10일 전 — 활성). 모델 3종(Needle · Whistle · Mirage)은 별도 카드/HF 호스팅으로 추정 — **카드 확인은 볼트 미실시**(README 미판독 한계).

## 관련 페이지
- [[Cactus-Compute]] — 제작 조직 엔티티(12-07 신설 · mirage 배포 조직) — 이 레포가 그 정체 확인
- [[mirage]] — 탑재 이미지 설명 모델(dl:♥ 256:1 역전의 "번들 가설"과 직결)
- [[임바디드-AI]] — 온디바이스 AI 축
- [[Strata]] — 원클릭 추론 경로 대조(데스크톱 GPU · 대형 MoE)
- [[basalt]] — 원클릭 추론 대조(Blackwell 전용)
- [[local-llm]] — 소속 도메인

## 원본
- 출처: https://github.com/cactus-compute/cactus
- 검증: 볼트 GitHub API 실측 2026-12-09 — ★15,302(수집기 정확 일치 · 대차 0) · Apache-2.0 · 생성 2026-02-24 · push 2026-11-29 일치 확인
- 신뢰도: ⭐⭐ (★15,302 · 2026-02 신생(10개월) · 라이선스 확인 — 단 성능·지연 수치 0건 · README 본문 미판독 · 탑재 모델 카드 미확인)
- 한계: **README 본문 직접 판독 미실시** — 수집기 한줄요약 + API 메타 기반. "Sub-50mb"의 정의, 지원 기기 범위(Android/iOS 바인딩 유무), 모델별 정확도·지연, 텔레메트리 전송 항목은 전부 미확인. mirage 번들 여부("런타임 번들 가설")는 설치 스크립트 판독으로만 검증 가능 — 볼트 12-07 한계 기재 유지.
