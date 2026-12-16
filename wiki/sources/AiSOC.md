---
title: "AiSOC — 셀프호스팅 AI 보안관제센터(에이전트 조사 + 사람 승인 + Investigation Ledger)"
type: source
domain: ai-news
tags: [ai-news, github-trending, security, soc, agent, self-hosted, mcp, ollama]
created: 2026-12-16
updated: 2026-12-16
sources: [https://github.com/beenuar/AiSOC]
reliability: medium
---

**레포**: beenuar/AiSOC · ★**9,022**(볼트 GitHub API 재확인 · 당일 +153) · Python · AGPL-3.0 · 생성 2026-05-02 · push 12-16 · 포크 1,000 · 오픈이슈 34

## 핵심 인사이트
> [!insight] "조사는 에이전트, 승인은 사람" — 보안 운영에 히튼더루(human-in-the-loop)를 구조로 박은 SOC
> 파이프라인: 보안 텔레메트리 수집·정규화 → 탐지 룰 실행(라이브러리 7,409개 중 **실제 발화 검증된 3,027개**) → 인시던트 상관분석 → **LLM 에이전트가 조사하고 모든 프롬프트·도구 호출을 Investigation Ledger에 기록** → 사람 승인 후 대응. 커넥터 98종(Splunk·Sentinel·CrowdStrike·Okta·AWS 등), Splunk SPL/KQL/EQL 룰 변환기, MCP 서버 내장. 12-14 배치 [[agnes-harness]]의 3단 승인 모델과 같은 "신뢰 계층" 설계가 보안 도메인에서의 표본.

> [!warning] 기본 모델은 프런티어가 아니고, 측정도 안 했다고 자인
> 기본 내장 모델은 Ollama llama3.2 3B(CPU). README 자인: *"프런티어 모델 아님 — 50건 중 JSON 강제 전 44건·후 50건 사용가능 출력", "호스팅 모델은 한 번도 측정 안 함"*. 즉 **에이전트 조사 품질에 대한 정량 근거 0**. Docker 8GB RAM 필요. AGPL-3.0 — SaaS 편입 시 소스 공개 의무([[자기제한-명시]] 라이선스 분모형).

## 도메인별 추출 (ai-news 템플릿)
- **신뢰도**: ★9,022(API 재확인) · 생성 2026-05-02(7개월 만 9천 스타 — 급등-급擡쇠형 곡선 추적 대상) · 단 자사 벤치 0 · 호스팅 모델 미측정 자인 → medium.
- **즉시 활용**: NO — 보안 실무 도입은 커넥터·텔레메트리 준비가 별도 필요. **구조 학습용으로는 YES**: Investigation Ledger(프롬프트·도구 호출 전량 기록)는 볼트 [[AutoRAG-증거-장부]]와 동형 발명 — "에이전트가 한 일의 증거를 생성 이전에 고정".
- **6개월 영향**: SOC 제품군의 "AI 코파일럿"이 "에이전트 조사 + Ledger 감사" 구조로 이동하는지. 승인 게이트가 규제 산업(보안·금융) 에이전트 배포의 표준 템플릿이 될 가능성.
- **대체 관계**: 상용 XDR/SOAR의 LLM 기능 vs 셀프호스팅 AiSOC. 기존 SIEM(Splunk 등)을 대체가 아니라 **커넥터로 감싸는** 포지션.
- **허와 실**: "7,409개 룰" 중 실행되는 것은 3,027개 — 자체 필터링은 정직하다([[자기제한-명시]] 긍정). "AI가 조사한다"의 실체는 3B 모델 — 품질 가정 금지.
- **액션**: 없음(실험 보류) — Investigation Ledger 구조만 [[AutoRAG-증거-장부]] 페이지에 좌표 기록.

## 관련 페이지
- [[AutoRAG-증거-장부]] — Investigation Ledger와 동형(증거 고정 선(先) 생성)
- [[agnes-harness]] — 승인 계층의 에이전트 하니스 표본(12-14)
- [[AI-에이전트-프레임워크]] — "조사=에이전트 · 승인=사람" 역할 분해 축
- [[serena]] · [[deja-vu]] — 같은 배치 에이전트 인프라 3종
- [[hermes-agent]] — 볼트 기보유 에이전트 하니스와의 구조 대조

## 원본
- 출처: https://github.com/beenuar/AiSOC
- 신뢰도: ⭐⭐ (GitHub API 실측 · 자사 벤치 0 · 호스팅 모델 미측정 자인)
