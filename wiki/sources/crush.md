---
title: "crush — Charmbracelet(터미널 UI 명가)의 터미널 코딩 에이전트: 세션 중 모델 교체(컨텍스트 보존)·LSP 컨텍스트·MCP(http/stdio/sse)·Claude Channels 실시간 이벤트 푸시, 라이선스는 FSL-1.1-MIT(2년 후 MIT 전환 — GitHub API NOASSERTION의 정체) (★29,677 · Go)"
type: source
domain: ai-news
tags: [ai-news, coding-agent, terminal, charmbracelet, mcp, lsp, fsl-license, multi-model, claude-channels, license-clause]
created: 2026-12-14
updated: 2026-12-14
sources: [https://github.com/charmbracelet/crush]
reliability: medium
---

# crush — charmbracelet/crush

**URL**: https://github.com/charmbracelet/crush
**지표**: ★**29,677**(볼트 GitHub API 실측 2026-12-14 · 수집기와 정확 일치 · 당일 +61) · Go · 라이선스 GitHub API NOASSERTION(종류 미확인 상태) — **LICENSE.md 직접 판독 2026-12-14로 FSL-1.1-MIT 확인** · 생성 2025-05-21 · push 당일 · 설치 경로 brew·npm·winget·FreeBSD pkg·go install · README 자인 "Charm 생태계 40k+ 애플리케이션 기반"

## 핵심 인사이트
> [!insight] **"TUI 명가의 코딩 에이전트 진입 — 차별점은 '세션 중 모델 교체하며 컨텍스트 유지'와 라이선스 선택(FSL)"**
> README 기능 8항목: **Multi-Model**(OpenAI·Anthropic 호환 API로 자유롭게 추가) · **Flexible — 세션 중 LLM 교체 + 컨텍스트 보존**(볼트 관점 핵심 차별점) · **Session-Based**(프로젝트별 다중 세션·컨텍스트) · **LSP-Enhanced**(개발자처럼 LSP를 컨텍스트로 사용) · **MCP 확장**(http·stdio·sse) · **Channel-Ready — MCP 서버가 Claude Channels로 실시간 이벤트(CI 실패·웹훅 등)를 세션에 푸시, 사람이 타이핑하지 않아도 대응** · macOS·Linux·Windows(PowerShell·WSL)·Android·FreeBSD·OpenBSD·NetBSD · Charm 생태계 기반. 볼트 README 판독에서 새로 확인된 층위: Charm이 Crush의 공식 모델 프로바이더 **Hyper**(open-weight 기반, ZDR·GDPR 표방, 구독+선불)를 함께 밀고 있고, 기본 모델 목록은 커뮤니티 저장소 **Catwalk**에서 관리. 그 외: **서버/클라이언트 모드 + HTTP API**, Bash 스크립트로 프로바이더·도구를 추가하는 플러그인, 자기 설정용 내장 스킬("대부분 원하는 걸 말하기만 하면 됨"), hooks 지원.

> [!warning] 라이선스는 오픈소스 표준이 아니다 — FSL-1.1-MIT (NOASSERTION의 정체)
> GitHub API license.spdx_id는 **NOASSERTION**(12-13 [[sf-skills]] 선례와 동일 상태) — 원인은 LICENSE.md 직접 판독으로 확인: **Functional Source License v1.1, MIT Future License(Copyright 2025-2026 Charmbracelet, Inc.)** 로, SPDX 미등록 커스텀 라이선스라 API가 분류하지 못한다. 조항: "Competing Use"(본 소프트웨어를 대체하는 상업 제품·서비스로 제공하는 용도)만 금지하고 나머지는 허용, **공개 2주년부터 자동으로 MIT로 전환**하는 "Grant of Future License" 포함. 또한 파일 후미에 **"Copyright (c) 2025-03-21 - 2025-05-30 Kujtim Hoxha" 명기 MIT 블록**이 별도로 존재 — 레포 생성일(2025-05-21)과 겹치는 구간이어서 초기 개발자 표기로 추정하나, 경위는 미확인. [[Claude-Code-워크플로우]] 중심의 볼트에서 crush는 대안 평가 축이며, 도입 검토 시 라이선스 조항이 선행 검토 항목.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★29,677·당일 +61 — 수집기와 일치. README·LICENSE.md 직접 판독 완료. charmbracelet은 터미널 UI 분야의 장기 검증 조직(README 자인 "40k+ 애플리케이션"은 생태계 전체 수치) → 코드 품질 리스크는 낮은 편, **라이선스 리스크는 별도 항목**으로 관리.
- **즉시 활용**: **중간** — 설치 경로가 다양하고 로컬 모델·Bedrock·Vertex 지원. 다만 볼트는 Claude Code 정착 환경이며, crush의 킬러 기능인 "세션 중 모델 교체"는 Claude Code의 모델 전환으로 부분 대체 가능 → 도구 전환 비용이 즉시 편익을 넘는다. 단 Crush의 Claude Channels 실시간 이벤트 푸시 지원은 Claude Code 생태계 기능을 제3자 에이전트가 받는 사례라 워처리 가치.
- **6개월 영향력**: charmbracelet급 TUI 조직이 코딩 에이전트에 진입한 것 자체가 시그널 — 터미널 UX 노하우가 코딩 에이전트 쪽으로 이동 중. FSL(2년 MIT 자동 전환) 모델이 코딩 에이전트 툴링의 라이선스 표준 대안이 되는지, Hyper라는 자사 모델 프로바이더 결합이 유지되는지가 관전 포인트.
- **대체 관계**: Claude Code와 **직접 경쟁**(터미널 코딩 에이전트). 볼트의 [[Claude-Code-워크플로우]] 계열이 차지하는 자리의 대안 축. 모델 중립성(멀티모델 + 로컬 모델)과 플랫폼 폭(Android·BSD 포함)은 crush 우위, Claude 생태계 깊이와 볼트 기존 자산 호환은 Claude Code 우위.
- **허와 실**: **실** — 기능 목록이 구체적(http/stdio/sse, 플랫폼 목록, 설치 경로, Catwalk 커뮤니티 모델 카탈로그)하고 라이선스 전문이 공개. **허** — "Your new coding bestie" 식 마케팅 톤, "Industrial Grade: 40k+ applications"는 crush 자체 수치가 아니라 Charm 생태계 전체 수치, README 절반 가까이 Hyper 유료 모델 크로스셀.
- **액션**: (1) 라이선스 FSL-1.1-MIT 확인 기록 완료 — NOASSERTION 상태 그대로 두지 말 것 (2) 도입 검토 시점이 오면 Competing Use 조항이 볼트 사용 형태에 걸리는지 확인 + 세션 중 모델 교체의 컨텍스트 보존 실험 (3) 향후 코딩 에이전트 비교 시 [[AI-에이전트-프레임워크]] 축에 인용.

## 관련 페이지
- [[charmbracelet]] — 제작 조직(터미널 UI 명가)
- [[Claude-Code-워크플로우]] — 볼트 기준 도구 축(crush는 대안·비교)
- [[AI-에이전트-프레임워크]] — 코딩 에이전트 소속 축
- [[sf-skills]] — GitHub API NOASSERTION 상태를 그대로 기록한 선례(12-13)
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/charmbracelet/crush
- 검증: 볼트 GitHub API 실측 2026-12-14 — **★29,677 · Go · 생성 2025-05-21 · push 당일**(수집기 값과 정확 일치 · 당일 +61) · license API 확인 시도 → spdx_id NOASSERTION · **LICENSE.md 직접 판독 2026-12-14** — FSL-1.1-MIT · 2년 MIT 전환 조항 · Kujtim Hoxha 명기 MIT 블록 확인 · 볼트 README 판독 2026-12-14
- 신뢰도: ⭐⭐ (README·LICENSE 직접 판독 완료 · ★29,677 · 당일 +61 · 라이선스 전문 확인 — 단 FSL은 오픈소스 표준이 아니므로 "오픈소스"로 표기 금지)
- 한계: 세션 중 모델 교체의 내부 구현(컨텍스트 보존 방식 — 캐시 재사용인지 전체 재전송인지)은 README에 미서술 · Hyper 요금·ZDR 조건 세부는 미판독 · "40k+ applications"의 산출 근거 미확인 · Kujtim Hoxha MIT 블록의 경위는 미확인(추정 표기)
