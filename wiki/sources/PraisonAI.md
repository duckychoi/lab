---
title: "PraisonAI — 5층으로 감싼 에이전트 프레임워크. 종료 이유를 열거형으로 노출하고 doom-loop 감지가 기본 켜짐"
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-framework, local-llm, mcp, doom-loop, harness-design, AI-에이전트-프레임워크]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# MervinPraison/PraisonAI — 로컬 모델로 오프라인 실행되는 Python 에이전트 프레임워크

**URL**: https://github.com/MervinPraison/PraisonAI
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **10,140**(수집기와 **완전 일치**) · fork **1,789**(수집기 1,793 대비 −4) · **MIT** · Python · created **2024-03-19**(약 22개월 개발) · pushed 2026-12-13 · open issues **165**(이슈밀도 **1.63%** — 오늘 내 배치 3건 중 최고: khazix-skills 0.05% · Concat 1.27%) · 오늘 **+203**

> [!insight] 핵심 인사이트 — **5층 스택이 "디버깅 축"이고, 종료 이유가 열거형으로 노출된다**
> README 의 설계 골격: **Prompt → Context → Harness → Loop → Graph** 의 5중 래핑 + 바깥의 **⬡ Managed**(어디서 실행하나). 자기 서술: *"Most frameworks hand you one or two layers and leave the rest as homework"* / *"Each layer wraps the one inside it. When an agent misbehaves, the layer tells you where to look."* — 층 구조를 기능 나열이 아니라 **오동작 원인 좌표계**로 파는 점이 차별.
> 🏆 **Layer 4 Loop** 의 `completion_reason` 열거 — **`goal | no_tool_calls | max_iterations | timeout | doom_loop | needs_help | error`**: 루프가 왜 끝났는지를 프로그램으로 판독 가능하게 노출한다. **doom-loop 감지가 기본 켜짐** — 반복되는 동일 도구 호출과 A→B→A→B 진동을 잡고, **출력이 계속 바뀌는 poller 는 잡지 않는다**(오탐 방지 조건 명시). 장시간 자율 실행의 최대 리스크(고착)를 프레임워크 기본값으로 다룬 구현.
> 🎯 README 의 진단이 볼트 좌표와 정확히 겹친다: *"The harness is commoditising; **where** the agent executes is the next multiplier."* → [[하네스-설계-축]] — 하네스보다 **실행 장소(sandbox)가 다른 축**이라는 주장([[CubeSandbox]]·샌드박스 계열과 같은 방향).

## 구조 상세 — 수집기가 안 읽은 후반부에서 확보

| 층 | 질문 | 파라미터 |
|---|---|---|
| 1 · Prompt | 명확히 말했나 | `instructions=`, `role/goal/backstory`, `output=`, `templates=` |
| 2 · Context | 창에 올바른 게 있나 | `memory=`(쓰기) · `knowledge=`(선별·RAG) · `context="summarize"`(압축) · **isolate = `handoffs=[specialist]`** — 하위 에이전트가 전체 대화가 아니라 **최근 몇 메시지 + 도구 교집합**만 상속 |
| 3 · Harness | 행동하고 검증되나 | `tools=`, `MCP()`, `guardrails=`, `approval=`, `hooks=`, `sandbox=` — *"Agent = Model + Harness"* |
| 4 · Loop | 언제 멈추나 | `ExecutionConfig(max_iter, max_budget, on_budget_exceeded)`, `autonomy=True`, `reflection=`, doom-loop 감지 |
| 5 · Graph | 누가 언제, 누가 누구를 검증하나 | `AgentFlow` — `route()` · `parallel()` · `loop()` · `repeat(until=)`(평가자-최적화자), **YAML 로도 동일 그래프 표현** |
| ⬡ Managed | 어디서 돌아가나 | `tools_run_on="docker"` — 팀·워크플로가 **하나의 샌드박스를 공유**(1단계가 쓴 파일을 2단계가 읽음), 추론은 로컬 유지 |

- **로컬 실행 경로**: `Agent(model="ollama/llama3.2")` 한 줄로 **Ollama · vLLM · LM Studio** 연결, API 키 불필요 → 같은 배치 [[ollama]] 가 이 프레임워크의 대표 백엔드. 메모리·지식(RAG)은 *"zero extra deps to start"*.
- **주변 제품**: 터미널 코딩 에이전트(`praisonai code`), 메신저 봇, **MCP 서버 패키지(도구 85개)**, 파인튜닝("자기 과거 작업으로 오픈 모델 학습") — 프레임워크 본체와 별도 패키지 분리. **PraisonAI Ship(OpenShip)**: 선언적 `.praisonai/approvals.yml` 로 PR 셀프리뷰·스튜어드 — *"draft PRs only; never merges"* 자인.

> [!warning] 🔴 검증 공백 3건 — 전부 README 자기서술
> ① **벤치마크·품질 수치 0건** — README 수치는 *"다운로드 200만+"* 같은 사용량뿐. 기능 범위가 넓은 만큼 **각 기능(메모리·가드레일·샌드박스·AgentFlow)의 완성도는 전부 미검증**. ② *"규제 산업용 Private AI"* 는 **얼리 액세스** 단계라고 README 자인. ③ 이슈밀도 1.63%는 22개월 레포치고 중간 수준 — 유지보수 건강도 판단 근거는 부족.

## 도메인별 추출 (ai-news)

- **즉시 활용**: YES(조건부) — `pip install praisonai` 후 Ollama 백엔드로 로컬 에이전트 구성 가능. 다만 볼트에는 이미 [[hermes-agent]](★61K급)·[[openai-agents-python]](공식) 등 하네스 계열이 있어 **"5층 좌표계 + completion_reason"를 빌려볼 대조군**이지 즉시 갈아탈 이유는 약함.
- **6개월 영향력**: doom-loop 감지 + 종료 이유 열거는 장시간 자율 에이전트의 **공통 필요품**이 되어 간다([[hyperframes]]·[[CubeSandbox]] 계열과 다른 축에서). `tools_run_on="docker"` 의 샌드박스 공유 모델은 멀티 에이전트 비용 구조를 바꾸는 축.
- **대체 관계**: CrewAI/AutoGen류 다중 에이전트 프레임워크와 직접 경쟁 구도(볼트 미보유 계열). 로컬 LLM 에이전트에서는 [[kimi-cli]]·[[hermes-agent]] 와 같은 자리.
- **허와 실**: 허 — "5층 전부 커버"는 기능 존재 주장일 뿐 품질 미증명. 실 — 로컬 모델 연결 문법·MCP 85도구·YAML 그래프는 구체적이고 시도 비용이 낮다.
- **액션**: 로컬 모델로 AgentFlow(route+parallel) 1개 그래프를 돌려 **completion_reason 분포를 실측** — doom_loop 와 needs_help 가 얼마나 나오는지가 프레임워크 가치의 직접 지표.

## 관련 페이지
- [[AI-에이전트-프레임워크]] — 프레임워크 계열 개념 · [[하네스-설계-축]] — "harness commoditising" 진단의 동방향
- [[에이전트-메모리-레이어]] — Layer 2 의 4연산(write/select/compress/isolate)
- [[ollama]] — 대표 로컬 백엔드(같은 배치) · [[khazix-skills]] · [[Concat]] · [[TokenEconomizer]]
- [[hermes-agent]] · [[openai-agents-python]] · [[superpowers]] · [[multica]] · [[OpenManus]] — 하네스·프레임워크 선례

## 원본
- 출처: https://github.com/MervinPraison/PraisonAI
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★10,140 **완전 일치** · fork 1,789(수집 1,793 **−4**) · MIT ✓ · Python ✓ · created 2024-03-19 · pushed 2026-12-13 · open issues 165 — **대차 0건**
- 확인 범위: ✅ **README 74,294B 중 Five-Layer Stack · Loop · Managed 섹션 추가 확보** — 🔴 **수집기가 앞 6.5천 자만 읽은 구간을 넘어 구조·종료-이유·샌드박스 공유 설계를 열람**(전문 열람은 아님 — 후반부 CLI/파인튜닝 상세 미독) · 🔴 미실행(설치·로컬 에이전트 미구동) · praison.ai 문서 사이트 미열람
- 신뢰도: ⭐⭐⭐ **medium** — 메타 완전 일치 + 구조 문서 전문 대조 · **기능 완성도·벤치 수치 0건 자기서술** · 22개월 레포로 유지보수 신뢰는 중립
