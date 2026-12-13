---
title: "ollama — ★190,040이 Trending 밖에서 4일 걸려 들어왔다. 그리고 README의 중심은 '모델 실행'에서 '에이전트 연결'로 옮겨왔다"
type: source
domain: local-llm
tags: [local-llm, ai-news, github-trending, runtime, llama.cpp, coding-agents, 선발창-누락, 하네스-설계-축]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# ollama/ollama — 로컬 LLM 실행 런타임

**URL**: https://github.com/ollama/ollama
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **190,040**(수집기 190,038, **+2 드리프트**) · fork **19,584**(일치) · **MIT**(일치) · Go · 생성 **2023-06-26**(일치) · push **2026-12-13** · open issues **5,132** · 🔴 **당일 Trending 7개 페이지(종합+언어별) 어디에도 없음**

> [!insight] 핵심 인사이트 ① — **★190,040은 볼트 최대급인데, 트렌딩 채널로는 영원히 안 들어온다**
> 볼트 소스 스타 상위 비교: [[openclaw]] **391,087** > **ollama 190,040** > [[anthropics-skills]] **173,849** > [[browser-use]] **113,014**. 그런데 이 레포는 **Trending 채널의 정의역 밖**에 있다(당일 조회 7개 페이지 전부 부재 — 이미 유명한 레포는 *변화* 창에 걸리지 않음) → [[선발창-누락]]. 이번 수록은 트렌딩이 아니라 **볼트 판정 → 수집 실행** 경로로 들어온 것: 12-09 특별 수록 승인 → 12-12 수집기 미이행("다음 배치 실행 요망" 주석) → **12-13 실행. 승인에서 실행까지 4일**. 🔴 사용자 지시(Trending 상위 5)의 **범위 밖 6번째 항목**임을 명시한다.
> 📌 이 페이지는 [[선발창-누락]] "승인-실행 간극" 추적의 **해소 이벤트**다 — 좌표가 살아남아 이행된 첫 사례.

> [!insight] 핵심 인사이트 ② — **README의 무게중심이 "모델 실행"에서 "에이전트 연결"로 옮겨왔다**
> 시작 안내문이 *"`ollama` 를 실행하면 모델을 돌리거나 **기존 에이전트·앱에 Ollama를 연결**하라"* 로 시작하고, `ollama launch` 통합이 **6종**: Claude Code · Codex · Copilot CLI · **DeepSeek Harness** · **Droid** · OpenCode + 개인 어시스턴트용 **OpenClaw**(`ollama launch openclaw` — WhatsApp · Telegram · Slack · Discord). 로컬 런타임이 **하네스의 하류 계층**으로 재배치된 모습 → [[하네스-설계-축]]. 모델 실행 자체는 `ollama run gemma4` 식의 한 줄.
> 구성: REST API(`localhost:11434/api/chat`) · Python(`pip install ollama`) · JS(`npm i ollama`) 라이브러리 · 설치 `curl -fsSL https://ollama.com/install.sh | sh` / Docker 공식 이미지. **백엔드는 llama.cpp 단일**(README 명시). *"locally or in the cloud"* 문구와 Ollama Cloud iOS 클라이언트(Quock ⬜ 미열람)가 존재 — 클라우드 전환 옵션을 안에 두고 있다.

## 도메인별 추출 (local-llm)

- **실용성 판단**: **배포 가능 — 사실상 로컬 LLM의 기본 런타임.** 설치 한 줄 · 모델 관리 · REST API · 하네스 연결까지를 한 프로세스가 담당한다. 지연시간·처리량 수치는 README에 없다([[kimi-k3-in-c]] 처럼 실측 사다리를 제공하는 볼트 소스와 대조).
- **Hermes 적용**: `ollama launch claude` 로 Claude Code에 로컬 모델을 붙이는 경로가 공식 문서화돼 있다. 같은 배치 [[TokenEconomizer]] 가 **Hermes Agent를 실험 지원**(0.22.5)하므로 "Ollama 로컬 모델 + Hermes 하네스" 조합의 좌표가 두 소스에서 교차 — ⬜ 볼트 미검증(설치·연결 테스트 미실행).
- **트레이드오프**: 🔴 **수치로 말할 수 없다** — 벤치 · tok/s · 하드웨어 요구 전무. 말할 수 있는 것은 구조적 트레이드오프: llama.cpp 단일 백엔드(범용성 vs 전문 백엔드 대비 성능 손실 가능성) · 클라우드 옵션 병존(로컬 순수성 vs 편의).
- **오픈소스 구현체**: **이 리포 자체**(MIT · Go · ★190,040). 오픈코어 요소 없음 — Ollama Cloud는 서비스이지만 런타임 전체가 공개.

> [!warning] 🔴 수치 0건과 이슈 규모
> README에 성능 주장이 아예 없다 — 신뢰도 문제라기보다 **런타임은 벤치를 내지 않는 자리**라는 유형 신호. open issues 5,132는 ★ 대비 2.7%(거대 레포 정상 범위)지만 **절대수로는 볼트 소스 최대급** — 사용자 규모의 그림자다. 수집기 한계 보존: README 앞 6.5천 자만 읽음(Community Integrations 목록 미판독).

## 관련 페이지
- [[선발창-누락]] — 승인-실행 간극 해소 이벤트 · [[하네스-설계-축]] — 런타임의 하류 재배치
- [[hermes-agent]] · [[TokenEconomizer]] — Hermes 하네스 좌표 교차
- [[ktransformers]] · [[kimi-k3-in-c]] — 로컬 추론 경로 비교(수치 공개 여부 대조)
- [[openclaw]] — 스타 비교 기준 + `ollama launch openclaw` 공식 연동
- [[PraisonAI]] — 같은 배치, Ollama를 로컬 실행 경로로 쓰는 프레임워크
- [[ollama]] — 운영 조직 엔티티

## 원본
- 출처: https://github.com/ollama/ollama
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★190,040(수집 190,038 → **+2 드리프트**) · fork 19,584(**일치**) · MIT ✓ · Go ✓ · 생성 2023-06-26 ✓ · push 2026-12-13 · open issues 5,132
- 확인 범위: README **19,433B** — 수집기가 앞 6.5천 자 판독, **볼트는 설치 · Get started(Coding/AI assistant) · REST API · Supported backends · Documentation 구간 직독(~50%)** + "cloud" 전문 검색. 🔴 Community Integrations 목록(후반 ~50%) 미판독 · 🔴 미실행(설치·런 미수행)
- 신뢰도: ⭐⭐ **medium** — 메타 거의 일치(+2 드리프트) · 사실형 레포(수치 주장 자체가 없어 검증 대상이 적음) · 단 **성능·하드웨어 정보는 0건**이라 실배포 판단 근거는 볼트 외부 테스트에 의존해야 함
