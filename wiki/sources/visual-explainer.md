---
title: visual-explainer — 터미널 ASCII 도표 대신 다이어그램 · 비교표 · 슬라이드를 자체 완결 HTML로 그려 브라우저로 여는 에이전트 스킬
type: source
domain: ai-news
tags: [ai-news, agent-skills, visualization, mcp, html-output, documentation]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/nicobailon/visual-explainer]
reliability: medium
---

# visual-explainer — ★11,585

**URL**: https://github.com/nicobailon/visual-explainer
**지표**: ★11,585(12-07 볼트 API 실측 · 수집기 12-06 11,534 — 하루 +51) · 포크 715 · MIT · 생성 2026-02-16 · 최근 푸시 11-25

## 핵심 인사이트
> [!insight] **에이전트의 산출물을 "터미널 텍스트"에서 "자체 완결 HTML"로 승격하는 축이 표준화되고 있다**
> "인증 흐름 다이어그램 그려줘" · /diff-review · /plan-review 같은 요청에 다크/라이트 테마 HTML 페이지를 생성하고, 상태 머신을 이벤트 단위로 재생하는 애니메이션 도표까지 지원한다. 설치는 Claude Code 마켓플레이스 플러그인 · Codex · Cursor · OpenCode · Antigravity · Pi 경로, 로컬 stdio MCP 서버 내장. 🎯 볼트가 이미 하고 있는 일(HTML 산출물 — skill-help.html류, dataviz 스킬)을 **범용 스킬로 포장한 것** — "에이전트의 설명을 사람이 읽는 문서로" 바꾸는 계층이 스킬 생태계에서 하나의 표준 카테고리로 굳어가는 신호다. HTML→PPTX(단순 덱) · ffmpeg+Chrome+playwright 1080p MP4 녹화(음성 API 키 있으면 내레이션)까지 이어지는 출력 확장선도 볼트 [[pptx-generate]]류 작업과 겹친다.

> [!warning] 정량 평가 0건 — 데모 위주
> 도표 품질·가독성에 대한 비교 실험이 없다. 기본 사용은 빌드·의존성 없음이지만 HTML→PPTX는 "단순 덱만 · 최선 노력"이라 실제 산출 품질은 직접 돌려봐야 안다.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★11.6k · MIT · 6개 하네스 설치 경로 — 채택은 넓으나 평가 근거 0.
- **즉시 활용**: **YES(부분)** — 볼트의 HTML 리포트·도표 작업(설계 리뷰 · diff 리뷰 문서화)과 직결. 설치 비용 거의 0, 단 PPTX/MP4 확장은 시험 후 판단.
- **6개월 영향력**: 에이전트 답변의 기본 산출물이 텍스트→HTML 문서로 이동하면, 스킬·MCP 조합에서 "시각화 출력"은 공통 부품이 된다 — 내 워크플로우의 리포트 단계를 이 카테고리로 통일할 수 있다.
- **대체 관계**: 터미널 ASCII 아트 도표 · 수기 matplotlib 호출의 일부를 대체. dataviz류 스킬과 역할 겹침 — "브라우저로 열리는 자체 완결 문서"가 필요한 자리에 배치.
- **허와 실**: 허 — "스킬 하나로 발표급 산출물"이라는 인상(정량 평가 0). 실 — 완결 HTML 생성·상태머신 재생·MP4 녹화의 기능 커버리지는 실재.
- **액션**: Claude Code에 설치해 diff-review 1건을 HTML로 받아보는 스모크(비용 0).

## 관련 페이지
- [[에이전트-스킬]] · [[Claude-Code-워크플로우]] — 스킬 생태계 출력 축
- [[dataviz]] — 볼트 시각화 스킬 (역할 겹침 대조)
- [[ui-ux-pro-max-skill]] · [[awesome-design-md]] — 같은 "에이전트 산출물 품질" 계열

## 원본
- 출처: https://github.com/nicobailon/visual-explainer
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★11,585 · MIT · push 11-25(수집기 12-06 ★11,534 대비 +51 자연 증가, 대차 없음)
- 신뢰도: ⭐⭐ (★11.6k · 기능 커버리지 실재 · 정량 평가 0건)
- 한계: PPTX·MP4 변환 품질은 "최선 노력" 명시 — 스모크 전까지 미검증.
