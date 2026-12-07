---
title: awesome-design-md — 실제 사이트의 디자인 시스템을 DESIGN.md 한 파일로 정리해 코딩 에이전트에 주입하는 134개 큐레이션
type: source
domain: video-saas
tags: [video-saas, design-reference, agent-skills, ui-ux, curation, star-scale]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/VoltAgent/awesome-design-md]
reliability: medium
---

# awesome-design-md — ★136,243

**URL**: https://github.com/VoltAgent/awesome-design-md
**지표**: ★136,243(12-07 볼트 API 실측 · 수집기 12-06 135,246 — 하루 +997 자연 증가) · 포크 14,857 · MIT · 생성 2026-03-31 · 최근 푸시 12-06 · 동일 조직([[VoltAgent]])이 [[ui-ux-pro-max-skill]](★159k)도 운영 — **스타 최상위 스킬 레포 2개를 보유한 조직**

## 핵심 인사이트
> [!insight] **"디자인 시스템"을 프롬프트가 아니라 문서로 주입하는 축이 상용화됐다**
> 각 항목은 Anthropic · Hugging Face · Midjourney · LangChain 등 **실제 서비스의 색 · 타이포 · 컴포넌트 규칙**을 마크다운 한 파일로 정리한 것이다. AGENTS.md가 "어떻게 만들지"라면 DESIGN.md는 "어떻게 보일지" — 프로젝트 루트에 두면 Claude Code · Stitch 등이 그 디자인 언어로 UI를 생성한다. 🎯 **"OO 사이트 느낌으로"라는 애매한 프롬프트를 대체하는 참고 문서**라는 점이 볼트 video-saas의 디자인 레퍼런스 축과 직결: 프롬프트로 스타일을 설명하는 대신 검증된 규칙 문서를 컨텍스트에 넣는 방식은 내 SaaS UI 생성 워크플로우에 바로 이식 가능하다.

> [!warning] 큐레이션 목록이지 도구가 아니다 — 품질 보장 장치 없음
> ① **정량 평가 0건** — "이 DESIGN.md를 넣으면 생성 UI가 얼마나 비슷해지는가" 비교 실험이 없다(생성 결과 품질은 미검증). ② 일부 항목은 레포 안 파일이 아니라 **getdesign.md 외부 링크**라 원본 이동·삭제 시 끊긴다. ③ README에 유료 요청 · 스폰서 배너가 섞여 있다 — 큐레이션 중립성이 상품화된 상태. ★135k라는 규모는 수요의 증거이지 품질의 증거가 아니다([[계수기-배수]] · [[관심-검증-역상관]] 관점).

## 도메인별 추출 (video-saas)
- **디자인 레퍼런스**: 실제 서비스의 색상·타이포·컴포넌트 규칙이 문서 단위로 공개 — 내 SaaS UI 작업 시 "Midjourney 스타일 DESIGN.md를 컨텍스트에 주입" 방식으로 프롬프트 노동을 줄일 수 있다.
- **기능 벤치마킹**: 구현 난이도는 거의 0(문서 주입) — 차별점은 큐레이션 커버리지. 내가 만드는 것이라면 "내 도메인의 DESIGN.md 세트"를 자체 구축하는 것이 곧 자산이 된다.
- **경쟁 우위 빈틈**: 목록은 있지만 **적용 결과의 정량 검증이 없다** — "DESIGN.md 주입이 생성 UI 일관성을 실제로 얼마나 올리는가"를 측정한 자리가 비어 있다. 작은 벤치(같은 프롬프트 ± DESIGN.md 비교)만 해도 차별화 콘텐츠가 된다.
- **워크플로우**: Claude Code 등에 AGENTS.md(방법) + DESIGN.md(보임) 2문서로 시스템 프롬프트를 구성하는 패턴 — [[에이전트-스킬]] 설계 시 "룩"을 별도 문서로 분리하는 규약으로 일반화 가능.
- **크리에이터 인사이트**: 사용자가 원하는 것은 "그 사이트 같은 느낌"이고 툴이 줘야 하는 것은 그 느낌의 재현 가능한 규칙 — 감각 서술(프롬프트)과 규칙 문서(DESIGN.md)의 갭이 이 레포의 인기를 만든 수요 구조.

## 관련 페이지
- [[ui-ux-pro-max-skill]] — 같은 VoltAgent의 선행 스킬(규칙 CSV 검색형) · 이 레포는 그 CSV를 "사이트별 문서"로 다시 포장한 계열
- [[VoltAgent]] — 에이전트 스킬 큐레이션 조직
- [[에이전트-스킬]] · [[Claude-Code-워크플로우]] · [[바이브코딩]]
- [[계수기-배수]] · [[관심-검증-역상관]] — ★규모 ↔ 정량 근거 부재 관점

## 원본
- 출처: https://github.com/VoltAgent/awesome-design-md
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★136,243 · MIT · push 12-06(수집기 12-06 ★135,246 대비 +997 자연 증가, 대차 없음)
- 신뢰도: ⭐⭐ (★136k로 규모는 최상위지만 큐레이션 목록 + 정량 평가 0건 — ui-ux-pro-max-skill(★159k · medium)과 동일 등급)
- 한계: 생성 UI 품질에 대한 비교 실험 부재 — 실제 효과는 직접 적용 전까지 미검증.
