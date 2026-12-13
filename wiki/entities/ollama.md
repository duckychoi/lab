---
title: "ollama — 로컬 LLM 런타임 · ★190,040 (볼트 소스 2위, Trending 밖 수록)"
type: entity
domain: local-llm
tags: [local-llm, entity, github-org, runtime, llama.cpp, coding-agents, on-device]
created: 2026-12-13
updated: 2026-12-13
sources: [ollama.md]
reliability: medium
---

# ollama

로컬 LLM 실행 런타임 **[[ollama]]**(GitHub org `ollama`)의 제품·조직. ★**190,040** · fork 19,584 · MIT · Go · 생성 **2023-06-26** · push 2026-12-13 — 볼트 소스 중 [[openclaw]] 391,087 다음 **2위**([[anthropics-skills]] 173,849 상회).

> [!insight] 🎯 볼트 좌표 — **local-llm 도메인의 기본 런타임이자 하네스의 하류 계층**
> llama.cpp 위의 배포·관리 계층(설치 한 줄 · 모델 관리 · REST API `localhost:11434/api/chat` · Python/JS 라이브러리). README 무게중심이 "모델 실행"에서 **"에이전트 연결"**(`ollama launch` — Claude Code · Codex · Copilot CLI · DeepSeek Harness · Droid · OpenCode + OpenClaw 메신저 어시스턴트)으로 옮겨왔다 → [[하네스-설계-축]] · 클라우드 옵션(*"locally or in the cloud"* · Ollama Cloud iOS 클라이언트 존재)을 안에 둔다. ⬜ 법인 구조(Ollama, Inc. 여부)·클라우드 요금제 미확인 — 신뢰도 medium의 이유.
> 같은 배치 [[PraisonAI]] 가 Ollama를 로컬 실행 경로로, [[TokenEconomizer]] 가 Hermes Agent 실험 지원으로 지목 — **로컬 모델 × 하네스 × 비용**의 좌표가 한 배치에서 교차.

## 관련 페이지
- [[ollama]] — 주요 레포(볼트 소스 페이지)
- [[hermes-agent]] · [[ktransformers]] · [[kimi-k3-in-c]] — 로컬 추론·하네스 경로
- [[선발창-누락]] — 이 조직이 트렌딩 채널에 안 걸리는 이유
- [[openclaw]] · [[anthropics-skills]] — 스타 규모 비교
