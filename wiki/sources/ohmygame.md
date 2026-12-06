---
title: ohmygame — 에이전트가 기획·에셋·코드·플레이테스트·배포까지 하는 데스크톱 게임 스튜디오 (베타)
type: source
domain: video-saas
tags: [video-saas, github-trending, agent-studio, game-dev, mcp, beta]
created: 2026-12-06
updated: 2026-12-06
sources: [https://github.com/WhiteTowerAI/ohmygame]
reliability: medium
---

# ohmygame — ★5,559

**URL**: https://github.com/WhiteTowerAI/ohmygame
**지표**: ★5,559(12-06 볼트 API 실측 · 수집기 12-05 5,383 — 하루 +176 자연 증가) · 종합 Trending TypeScript · Apache-2.0 · TypeScript(Bun · Electron) · 생성 2026-08-11 · 릴리스 v0.0.0-beta.5.14(2026-12-04 — 사흘에 1회꼴 베타)

## 핵심 인사이트
> [!insight] **"평가한" 에이전트 공정의 "실제 제품형"이 3개월 만에 등장했다**
> 12-03 수록 [[GameBench]]가 학술적으로 다룬 "게임 제작 전 공정 에이전트"의 상용 구현이 베타로 도착. 게임 설명 → 기획서 → 이미지·영상·3D·애니메이션·음성·효과음·음악 생성 → 코드 → **라이브 프리뷰에서 에이전트가 직접 플레이해 고장을 찾고 수정** → 링크 배포(멀티플레이 방 · 로그인 · 세이브 · 리더보드). 핵심 차별점은 **플레이테스트 루프** — 생성만 하고 끝나는 에이전트 툴과 달리 스스로 검증한다.

> [!insight] 모델 미내장 + MCP 노출 — 수익 구조가 "하네스"다
> 모델은 내장하지 않고 Claude Code · Codex · OpenCode 또는 40+ 제공사 API 키 연결(실행당 크레딧 없음), 반대로 캔버스 · 미디어 생성 · 플레이테스트를 **MCP로 외부 에이전트에 노출**. 자사는 오케스트레이션 캔버스를 팔고 모델 비용은 사용자 부담 — [[pi-agent-harness]] 계열 "하네스가 제품" 전략의 게임 도메인판.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 내 SaaS 관점에서 배울 것은 ① 단일 캔버스에 생성·편집·테스트·배포를 통합한 워크플로우 설계 ② MCP 서버로 자사 기능을 외부 에이전트에 개방하는 배포 전략 ③ 플레이테스트 같은 "자동 검증 단계"를 제품 흐름에 내장하는 방식. 난이도: 캔버스+Electron+Bun 스택, 에셋 파이프라인 조합이 무거움.
- **크리에이터 인사이트**: 사용자가 원하는 것은 "게임"이지 "툴" — 링크 배포(멀티플레이 · 세이브 · 리더보드 포함)까지가 제품 완성점이라는 설계.
- **워크플로우**: 설명 → 기획 → 에셋 → 코드 → 프리뷰 플레이테스트 → 수정 → 배포. end-to-end 단일 흐름.
- **경쟁 우위 빈틈**: Godot · Unity · Unreal · Blender · Aseprite · Tiled · 위챗/더우인 미니게임 플러그인 — 기존 파이프라인 흡수 전략. 반면 **정량 평가 0건**, Windows 빌드 코드 서명 없음, 릴리스 빌드 텔레메트리 기본 전송(설정에서 끔 · 소스 빌드는 없음).
- **한계**: macOS(Apple silicon) · Windows만. 베타 품질 감안 필수.

## 관련 페이지
- [[GameBench]] — 같은 문제의 학술 평가(12-03 수록)
- [[ui-ux-pro-max-skill]] · [[openui]] — 에이전트 UI/제품 생성 인접
- [[pi-agent-harness]] — "하네스가 제품" 선례
- [[video-saas]]

## 원본
- 출처: https://github.com/WhiteTowerAI/ohmygame
- 검증: GitHub API 실측 2026-12-06 — ★5,559(수집기 5,383 대비 +176, 자연 증가) · Apache-2.0 · 릴리스 v0.0.0-beta.5.14. 기능 설명은 수집기 판독 인용
- 신뢰도: ⭐⭐ (★5.5k · 베타 · 정량 평가 0건)
