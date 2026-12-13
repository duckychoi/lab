---
title: jub0t — MCP 서버 내장 로컬 영상 편집기 Concat의 개발자(개인 추정)
type: entity
domain: video-saas
tags: [video-saas, entity, github-user, mcp, video-editing, rust, agpl]
created: 2026-12-13
updated: 2026-12-13
sources: [Concat.md]
reliability: low
---

# jub0t

로컬 영상 편집기 **[[Concat]]**(★27,044 · AGPL-3.0 · Rust · 생성 2026-08-25)의 개발자 GitHub 계정. **Rust 데스크톱 앱 + 내장 MCP 서버**(`concat --mcp`) — 에이전트가 창과 같은 편집 명령으로 컷 편집·자막·키프레임·4K 내보내기를 실행.

> [!insight] 🎯 **엔진 타입 → 도구 스키마 자동 생성**
> MCP 도구의 인자 스키마가 Concat API 자체 타입에서 생성돼 엔진과 도구 설명이 단일 출처로 동기화된다(`docs/MCP.md`). 도구 약 40개·11영역 + `edit_apply` 캐치올(여러 명령을 1 undo 스텝으로) + `preview_frame`(에이전트가 합성 프레임을 이미지로 검증하는 피드백 루프).

- **공개 규모**: 개인 개발자로 추정 — ⬜ 조직·팀 규모 미확인. 3.5개월 만에 ★27,044(당일 +284)로 성장 중.
- **라이선스**: AGPL-3.0 — 서비스 내장 시 소스 공개 의무 검토 필요([[VoiceStudio]] 선례와 같은 강한 카피레프트).
- ⬜ 미확인: AI 모델(자막·TTS·음성 복제·배경 제거)의 모델 출처·라이선스 · 성능 수치(전부 미공개).

## 관련 페이지
- [[Concat]] — 주요 레포
- [[After-Effects-MCP]] — 에이전트×편집 SW 패턴 개념 · [[video-shotcraft]] · [[OpenMontage]] — 편집 자동화 계열
- [[khazix-skills]] · [[PraisonAI]] · [[ollama]] · [[TokenEconomizer]] — 같은 배치 GitHub 소스
