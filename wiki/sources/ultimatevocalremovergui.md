---
title: "ultimatevocalremovergui (UVR6) — 로컬 AI 음원분리 GUI 전면 재작성(Roformer 계열 아키텍처 편입)"
type: source
domain: video-saas
tags: [video-saas, github-trending, audio-separation, stem, roformer, uvr, local, 영상편집]
created: 2026-12-16
updated: 2026-12-16
sources: [https://github.com/Anjok07/ultimatevocalremovergui]
reliability: high
---

**레포**: Anjok07/ultimatevocalremovergui · ★**28,012**(볼트 GitHub API 재확인 · 당일 +105) · Python · 라이선스 API상 NOASSERTION(코드 MIT · 모델·라이브러리는 각자 라이선스) · 생성 2020-07-20 · push 12-16 · 포크 2,163 · 오픈이슈 1,623 — **연식형 6.4년**([[계수기-배수]])

## 핵심 인사이트
> [!insight] 5년 된 음원분리 툴의 "v6 전면 재작성"이 트렌딩에 오른 이유 — 기존 엔진을 지우고 최신 아키텍처로 갈아탔다
> 노래를 **보컬·반주·드럼·베이스**로 분리하는 로컬 GUI. UVR6에서 **BS-Roformer·Mel-Band Roformer·SCNet·Bandit·Apollo** 신규 아키텍처를 편입하고 기존 MDX-Net·VR·Demucs도 유지. 커뮤니티 모델 다운로드 센터, 가중치 앙상블, 결과 스템 믹스 미리듣기, 오디오 도구 14종(타임스트레치·Matchering·Audio to MIDI 등), `UVR_CLI.exe` 배치 처리. **현재 Windows만**(NVIDIA GTX900~RTX50 · AMD · Intel Arc) — Mac/Linux는 예정, UVR5.6은 계속 제공.

> [!note] 볼트 워크플로 좌표 — 영상 편집의 보컬 제거·BGM 스템 추출에 바로
> 쇼츠·영상 파이프라인에서 원곡에서 보컬을 빼고 반주만 남기는 작업의 표준 도구. 단 Linux 서버 자동화는 아직 UVR5 기준 — v6 CLI는 Windows(`UVR_CLI.exe`). 라이선스 NOASSERTION의 실체는 "코드는 MIT, 포함된 모델 가중치는 각자 라이선스" — **배포물에 서드파티 모델이 섞이면 라이선스가 단일화되지 않는다**는 [[파라미터-다중표기]]와 다른 축의 재배포 함정.

## 도메인별 추출 (video-saas 템플릿)
- **기능 벤치마킹**: 로컬에서 스템 분리 + 배치 CLI + 모델 다운로드 센터 — "모델 마켓 + 실행기" 구조는 ComfyUI 계열과 동형. 내 SaaS에 구현하려면 Roformer 계열 추론 스택 + GUI, 난이도 중상(모델 라이선스 관리가 실질 병목).
- **크리에이터 인사이트**: 사용자가 원하는 것은 "분리"가 아니라 "바로 쓸 수 있는 스템" — 믹스 미리듣기·앙상블이 그 갭을 좁힌다.
- **워크플로우**: 모델 선택 → 배치 처리 → 미리듣기 → 내보내기. CLI 배치가 자동화의 진입점.
- **디자인 레퍼런스**: 해당 없음(GUI 수치 미측정).
- **경쟁 우위 빈틈**: Mac/Linux 부재 — 크로스플랫폼 웹 서비스형 경쟁자의 진입 여지.
- **액션**: Linux에서 UVR5.6 CLI 스모크 후보(보류 — 배치 우선순위 아님).

## 관련 페이지
- [[계수기-배수]] — 연식형 6.4년 급상승(2020년생 · v6 릴리스가 관심 재점화)
- [[ACE-Music-V1-Flash]] — 음악 생성 축(12-15 · magenta 선례 ai-news)과 반대 방향(분리)
- [[magenta-realtime-3]] — 실시간 반주 — 스템 분리와 결합 시 라이브 리믹스 좌표
- [[serena]] — NOASSERTION 라이선스 공통([[oraios]] 쪽도 API상 NOASSERTION)

## 원본
- 출처: https://github.com/Anjok07/ultimatevocalremovergui
- 신뢰도: ⭐⭐⭐ (GitHub API 실측 · 5년+ 유지보수 이력 · 단 분리 품질 벤치 수치 README 없음)
