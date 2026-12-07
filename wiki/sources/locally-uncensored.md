---
title: locally-uncensored — 채팅·이미지·영상 생성·코딩 에이전트를 묶은 설치형 로컬 AI 데스크톱 앱
type: source
domain: local-llm
tags: [local-llm, desktop-app, one-click, video-generation, macos-beta, unsigned-installer]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/PurpleDoubleD/locally-uncensored]
reliability: medium
---

# locally-uncensored — ★5,171

**URL**: https://github.com/PurpleDoubleD/locally-uncensored
**지표**: ★5,171(12-07 볼트 API 실측 · 수집기 12-07 5,171 — 동일, 대차 없음) · 오늘 +81 · AGPL-3.0 · 생성 2026-03-24 · 마지막 push 2026-12-07 · 최신 v3.1.5

## 핵심 인사이트
> [!insight] **"설치 마찰 제거"가 제품의 전부인 로컬 AI 번들 — 그리고 이름(포지셔닝)과 기능(범용)의 간극**
> Docker · 터미널 · 설정 파일 없이 설치 후 **모델 선택만**으로 채팅 · 이미지 · 영상 생성 · 코딩 에이전트(diff 먼저 표시) · 에이전트 모드를 한 앱에서 실행. 수동 설치 대비 제거한 마찰(환경 구성 · 의존성 · 터미널)이 곧 제품 가치 — [[Strata]]의 원클릭 접근과 같은 축을 "엔진"이 아니라 "앱"에서 해낸 형태. 권장 사양: 채팅 RAM 8GB · 이미지 VRAM 6–8GB · 대형 영상 모델 12GB 이상.
> 🟡 이름의 "uncensored"는 포지셔닝이고 앱 자체 기능은 **일반 로컬 AI 프런트엔드** — 기능 목록에 특별한 검열 우회 기능이 명시돼 있지 않다. 검색 유입이 이름에 의존하는 구조([[계수기-배수]] 관점 관찰).

> [!warning] macOS는 베타 — README가 한계를 스스로 명시
> 배포: Windows(주력 · 매 릴리스 테스트) · Linux · Android APK · **macOS(Apple Silicon, 베타 — "지금까지 Mac 1대에서만 실행", 원격 접속 · 자동 업데이트 미확인이라고 명시)**. [[자기제한-명시]] 긍정 반쪽 — 맥 지원의 미성숙을 숨기지 않았다. 단 **Windows 설치파일은 코드서명 없음**(SmartScreen 경고) — 설치 신뢰성은 미해결. 유료 LU Cloud(크레딧 €15 · 월 €19) 상업 연동이 있으나 로컬 모드는 무료.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 맥북 사용자는 **대기** — 베타 한계가 명시적("Mac 1대"). Windows/Linux에서는 비개발자에게 원클릭 로컬 AI 온보딩 경로로 유효. 영상 생성 요구는 VRAM 12GB+ — 소비자 GPU에서 무거운 축.
- **메모리 아키텍처**: 해당 없음(프런트엔드) — 내부적으로 로컬 모델 런타임을 묶는 구조라면 [[Strata]]·[[basalt]]류 엔진과 결합 가능성이 있으나 문서에 명시 없음.
- **Hermes(ChinameBot) 적용**: NO — 맥 베타 미성숙 + 코드서명 없음. 비개발자 배포용 프런트엔드 설계 참고(온보딩 단계 설계)만 가능.
- **트레이드오프**: 원클릭(제어력 포기) ↔ 수동 설치(정밀 제어). diff 먼저 표시 코딩 에이전트는 안전 기본값으로 평가 가능. 자동 업데이트 미확인(맥) — 유지보수 신뢰성이 배포 신뢰성보다 낮다.
- **오픈소스 구현체**: AGPL-3.0 · v3.1.5 · push 12-07(활성) — AGPL이라 SaaS 재이용 시 라이선스 주의.

## 관련 페이지
- [[Strata]] — 원클릭 축의 엔진 쪽(12-06 수록)
- [[basalt]] — 엔진 쪽 하드웨어 특화 포크(오늘 수록)
- [[local-llm]]
- [[계수기-배수]] — 이름 의존 포지셔닝 관찰

## 원본
- 출처: https://github.com/PurpleDoubleD/locally-uncensored
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★5,171(수집기 5,171과 동일, 대차 없음) · AGPL-3.0 · push 2026-12-07
- 신뢰도: ⭐⭐ (★5.2k · 활성 유지 · 맥 지원 베타 · 코드서명 없음 — 설치 신뢰성 미해결)
