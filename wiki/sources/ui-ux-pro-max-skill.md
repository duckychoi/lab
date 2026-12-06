---
title: ui-ux-pro-max-skill — 코딩 에이전트용 UI/UX 디자인 규칙 스킬 (CSV + BM25 검색)
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-skill, ui-ux, design-system, tool, self-limiting]
created: 2026-12-06
updated: 2026-12-06
sources: [https://github.com/nextlevelbuilder/ui-ux-pro-max-skill]
reliability: medium
---

# ui-ux-pro-max-skill — ★159,613

**URL**: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
**지표**: ★159,613(12-06 볼트 API 실측 · 수집기 12-05 158,934 — 하루 +679 자연 증가) · 종합 Trending Python · MIT · Python · 생성 2025-11-30 · push 2026-12-05 · 최신 릴리스 v2.15.0(2026-08-13 — 릴리스 없이 커밋만 지속)

## 핵심 인사이트
> [!insight] **스타 16만의 "스킬"은 모델이 아니라 CSV 데이터 + 검색 스크립트다**
> 제품 유형 194종 · 스타일 80종(활성 51) · UX 가이드라인 141개 · 산업별 추론 규칙 194개를 BM25로 검색해, 패턴 · 색상 hex · 폰트 조합 · 금지 패턴 · 출시 전 체크리스트(대비 4.5:1 · 포커스 표시 · reduced-motion · 반응형 4구간)를 묶은 디자인 시스템을 생성. 22개 스택(React · Next.js · Vue · SwiftUI · Flutter · shadcn 등) 가이드 포함. 에이전트가 만드는 UI의 "AI 보라색 그라데이션" 같은 기본값을 **규칙 데이터로 누르는** 접근 — 추론 모델 업그레이드와 무관하게 규칙만 교체하면 된다는 구조적 장점.

> [!note] 자기제한 명시 — [[자기제한-명시]] 긍정 사례
> README 데모 영상에 대해 **"스킬 이전 기록물, 런타임 테스트 아님"이라고 스스로 명시**. 초록(README)이 근거를 초과하지 않는 명시형. 다만 품질을 수치로 검증한 평가 자체가 없으므로, "159k 스타 = 품질 입증"으로 읽으면 안 된다 — 근거는 규칙 목록뿐.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★159,613(볼트 실측) — 스타 규모는 최상위. MIT · Python. 정량 평가 0건 → 실측 근거는 미약(⭐⭐).
- **즉시 활용**: YES — Claude Code 플러그인(`/plugin install`) · `gh skill install` · npm `ui-ux-pro-max-cli`(`uipro init --ai claude`) 설치. 저비용 실험 가능.
- **6개월 영향력**: 에이전트 UI 생성의 품질 하한을 "프롬프트"가 아닌 "규칙 DB"로 끌어올리는 흐름의 대표 사례. 스킬 + 검색형 지식의 패턴이 다른 도메인(범용 디자인 → 특정 제품 디자인 시스템)으로 복제될 것.
- **대체 관계**: 디자인 시스템 문서를 프롬프트에 붙여 넣던 수작업을 대체. 22개 스택 가이드는 수작업 스타일 가이드 검색을 흡수.
- **허와 실**: 허 — "159k 스타"는 커뮤니티 규모 신호일 뿐 품질 증거가 아님. 실 — 규칙·체크리스트 데이터는 구체적이고 즉시 사용 가능(4.5:1 대비 등 수치 포함).
- **액션**: 설치 후 실제 화면 1개 생성해 보고 금지 패턴(보라 그라데이션 등) 억제 여부 확인.

## 관련 페이지
- [[openui]] — UI를 아예 전용 언어로 생성하는 접근(데이터 vs 언어)
- [[ohmygame]] — 에이전트 제품화의 다른 축(게임 스튜디오)
- [[자기제한-명시]] — README 자기 명시 사례
- [[ai-news]]

## 원본
- 출처: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 검증: GitHub API 실측 2026-12-06 — ★159,613(수집기 158,934 대비 +679, 자연 증가) · MIT · push 12-05. 본문 기능 설명은 수집기 판독 인용
- 신뢰도: ⭐⭐ (스타 최상위 · 정량 평가 없음 · README 데모의 비런타임 성격을 스스로 명시)
