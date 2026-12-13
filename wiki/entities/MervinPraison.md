---
title: MervinPraison — 5층 에이전트 프레임워크 PraisonAI의 개발자(개인 추정)
type: entity
domain: ai-news
tags: [ai-news, entity, github-user, agent-framework, local-llm, python]
created: 2026-12-13
updated: 2026-12-13
sources: [PraisonAI.md]
reliability: low
---

# MervinPraison

에이전트 프레임워크 **[[PraisonAI]]**(★10,140 · MIT · Python · 생성 2024-03-19, 약 22개월)의 개발자 GitHub 계정. 문서 사이트 praison.ai. `Agent(model="ollama/llama3.2")` 한 줄로 로컬 모델 에이전트를 구성하는 5층 스택(Prompt→Context→Harness→Loop→Graph + Managed) 설계로 알려져 있음.

> [!insight] 🎯 **"harness 는 상품화되고, 실행 장소가 다른 배수다" — 하네스 축의 외부 동방향 진단**
> README 의 Managed 층 근거 문장(*"The harness is commoditising; where the agent executes is the next multiplier"*)이 볼트 [[하네스-설계-축]] 좌표와 같은 방향 — 하네스 자체보다 **샌드박스·실행 위치**가 다음 차별화 축이라는 주장. 구현으로는 `tools_run_on="docker"` 공유 샌드박스(1단계가 쓴 파일을 2단계가 읽는 팀 단위 실행)를 제시.

- **공개물**: praisonai 본체 외 별도 패키지 — 터미널 코딩 에이전트(`praisonai code`) · 메신저 봇 · **MCP 서버(도구 85개)** · 파인튜닝 · **PraisonAI Ship(OpenShip)**: 선언적 `.praisonai/approvals.yml` PR 셀프리뷰, *"draft PRs only; never merges"* 자인.
- ⬜ **미확인**: 개인 vs 소규모 조직(개인 유지로 보임) · "다운로드 200만+" 사용량 수치의 출처(PyPI 통계와 대조 안 함) · "규제 산업용 Private AI"(얼리 액세스)의 실체.
- 🔴 프레임워크 기능의 벤치마크·품질 수치는 전무 — 완성도 판단은 사용자 스모크에 의존.

## 관련 페이지
- [[PraisonAI]] — 주요 레포
- [[AI-에이전트-프레임워크]] · [[하네스-설계-축]] · [[에이전트-메모리-레이어]] — 계열 개념
- [[ollama]] — 대표 로컬 백엔드(같은 배치) · [[hermes-agent]] · [[openai-agents-python]] — 하네스 선례
- [[khazix-skills]] · [[Concat]] · [[TokenEconomizer]] — 같은 배치 GitHub 소스
