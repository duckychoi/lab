---
title: vectorize-io
type: entity
domain: local-llm
tags: [local-llm, agent-memory, 오픈코어, github, 조직]
created: 2026-09-26
updated: 2026-12-13
sources: [hindsight.md]
reliability: medium
---

# vectorize-io

[[hindsight]](★30,382 · MIT · Python) 개발. vectorize.io 운영.

> [!insight] 🎯 **비교의 신뢰 구조는 열고, 비교의 값은 닫았다**
> 이 조직의 특징은 한 README 안에 **정직과 봉인이 공존**한다는 것이다.
> - ✅ *"Other scores are **self-reported by software vendors**"* 라며 **자기 점수(제3자 재현)와 남의 점수(자기보고)를 스스로 구분**한다. 제3자는 **Virginia Tech Sanghani Center** 와 **The Washington Post**.
> - 🔴 그런데 **그 점수들이 전부 PNG 안에 있다**(README 442행 본문 벤치 수치 0개).
> 📌 **[[mem0ai]] 와 비교하면 대칭이 뚜렷하다** — mem0는 *"벤치 점수는 매니지드 플랫폼의 것"* 이라 자인하되 **평가 하네스를 오픈소스로 열었다**(자는 열고 피측정물은 닫음). vectorize-io는 **누가 쟀는지는 열고 얼마인지를 닫았다.** 둘 다 절반만 검사 가능하고, 닫힌 절반이 서로 다르다.

오픈코어 구조: OSS(MIT) + **Hindsight Cloud**(사용량 과금 · 99.9% SLA). README 405행이 *"Skip all of it with Hindsight Cloud"* 로 매니지드를 권한다 — [[mem0ai]] 에 이은 **에이전트 메모리 오픈코어 두 번째**.

논문 보유: arXiv **2512.12818**(⬜ 볼트 미열람).

⬜ **미확인**: 법인 실체 · 국적 · 규모 · Hindsight Cloud 가격.

## 관련 페이지
- [[hindsight]] · [[에이전트-메모리-레이어]] · [[mem0ai]] · [[mem0]] · [[벤치마크-이미지-봉인]] · [[자기제한-명시]]

> [!update] 2026-09-30 — [[hindsight]] ⭐**43,350** · 🔴 증분 3분의 1 축소 · 트렌딩 3위 유지
> 볼트 실측(09-30 09:13): ⭐**43,350**(수집기 43,342, +8) · fork **5,814**(완전 일치) · issues **172** · MIT · created 2025-10-30 · **pushed 2026-09-30** · 당일 **+1,593**
> 📉 당일 증분 **+4,007(09-27) → +4,561(09-29) → +1,593(09-30)**. 🎯 **그런데 순위는 3위 유지** — [[VoiceStudio]] 가 1위로 올라간 날이라 **순위는 자기 성장이 아니라 상대 속도의 함수**임이 드러났다 → [[측정도구-먼저-반증]].
> 🎯 이슈 비율 **0.40%** — 오늘 5건 중 2번째로 낮다(적체 없음 신호).

> [!update] 2026-12-12 — 🏆 **회사명 변경 공식 확인: Vectorize → Hindsight AI**
> GitHub org가 hindsightai/hindsight 로 이동(npm · Go 패키지 경로는 여전히 vectorize-io). 수집기 12-12가 새 org만 검색해 "미보유"로 분류 — 볼트는 기보유 **갱신**으로 처리 → [[정규명-우선-중복검사]].
> 볼트 실측(12-12 GitHub API): [[hindsight]] ⭐**71,091**(수집기 71,085 +6 드리프트) · fork 8,787 · MIT · created 2025-10-30 일치 · pushed 2026-12-11 — 09-30 43,350 대비 **+27,741(약 2.5개월)**. README 벤치 수치는 **여전히 이미지 봉인**([[벤치마크-이미지-봉인]]). 신기능: hindsight-litellm 래퍼 · Helm 차트 · hindsight-all 서버리스 임베디드 · MCP·코딩 에이전트 연동 · LLM 25개 이상 제공자(로컬 포함) · 저장소 PostgreSQL(내장 pg0 또는 외부). 상세는 [[hindsight]] 12-12 갱신 블록.

> [!update] 2026-12-13 — 🏆 **리다이렉트 공식 확인 — 이전 확정 · [[hindsight]] ★72,148(+1,057/일)**
> 볼트(12-13 GitHub API): 구 org `vectorize-io/hindsight` 조회 → **`full_name: hindsightai/hindsight`** · ★**72,148**(12-12 71,091 대비 +1,057 · 수집기 +1,058 · 드리프트 1) — 12-12 수집기 자기보고 *"이전 여부는 확인하지 않았다"* 를 볼트가 해소. **GitHub API 수준 1:1 리다이렉트 = 개명(이전) 확정.** 소스·엔티티·index의 URL/조직명을 hindsightai 기준으로 갱신. npm·Go 패키지 경로는 아직 vectorize-io — 패키지명 이동은 미관측.
