---
title: "repomix — 저장소 전체를 LLM 입력용 단일 파일로 묶는 CLI(Tree-sitter 시그니처 압축 · Secretlint 자격증명 제외 · MCP 서버 모드)"
type: source
domain: ai-news
tags: [ai-news, repo-packing, context-budget, tree-sitter, code-intermediate-representation, secretlint, mcp-server, claude-code-workflow]
created: 2026-12-08
updated: 2026-12-08
sources: [https://github.com/yamadashy/repomix]
reliability: medium
---

# repomix — ★29,727

**URL**: https://github.com/yamadashy/repomix
**지표**: ★29,727(12-08 볼트 GitHub API 실측 · 수집기 12-08 29,727 — 정확, 대차 없음) · 오늘 +55(Trending TypeScript) · MIT · 생성 2024-07-13 · 마지막 push 2026-12-06

## 핵심 인사이트
> [!insight] **"레포 → 컨텍스트 사이의 '패킹 계층'을 표준 도구로 굳힌 2024년 도구 — 컨텍스트 예산의 눈금을 파일 단위로 보여준다"**
> `npx repomix@latest` 한 번으로 레포를 `repomix-output.xml` 하나로 병합. `.gitignore` · `.repomixignore` 존중, 파일별 · 전체 토큰 수 표시(`--token-count-tree`), **Secretlint로 자격증명 형식 파일 자동 제외**, `--compress`(**Tree-sitter로 클래스 · 함수 시그니처만 추출**해 토큰 절감), `--remote user/repo` 원격 레포 직접 패킹(**원격 설정 파일은 기본적으로 신뢰하지 않음** — 공급망 방어 기본값), MCP 서버 모드 · Docker 이미지 · 웹 버전(repomix.com) 제공.
> 구조적 의미: `--compress`는 소스 코드를 [[코드-중간표현]](시그니처 목록)으로 바꿔 컨텍스트에 올리는 축 — "전체 본문"과 "요약" 사이의 중간 등급을 도구화한 것. [[바이브코딩]] 워크플로에서 컨텍스트 예산 관리의 실용 해법.

> [!note] 압축률 · 토큰 절감 수치는 README에 없다 — 대신 `--token-count-tree`로 사용자가 직접 실측하게 만들어 놓은 구조. 2024-07 도구로 신규가 아니며, 오늘 +55는 성숙 도구의 지속 트래픽.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★29,727(볼트 실측) · MIT · 2024-07 생성 2.4년차. 압축률 · 절감 수치 0건 — 단 토큰 카운트 도구가 내장돼 있어 "수치 없음"을 사용자 실측으로 채울 수 있다.
- **즉시 활용**: **YES** — 코드 리뷰 · 리팩터링 요청 시 레포를 통째로 컨텍스트에 넣을 때 바로 사용. `--remote user/repo`로 타인 레포도 패킹 가능. 볼트 워크플로우([[Claude-Code-워크플로우]])에 가장 낮은 마찰로 붙는 도구.
- **6개월 영향력**: 컨텍스트 창이 커져도 "무엇을 넣을지 고르는" 단계는 남는다 — 시그니처 추출(`--compress`) 같은 중간 표현 등급이 표준화되면 "레포 통째로" vs "시그니처만"의 비용-품질 커브가 관례화된다.
- **대체 관계**: 수작업 `find`+`cat` 조합 · 각종 repo-to-prompt 스크립트를 대체. MCP 서버 모드면 에이전트([[에이전트-스킬]])가 레포 패킹을 도구로 호출한다.
- **허와 실**: 실 — 토큰 카운트 · ignore 존중 · Secretlint 제외 · 원격 설정 불신뢰 기본값은 검증 가능한 명세. 허 — 압축률 주장 자체가 없어 "얼마나 절감되나"는 전부 사용자 실측 몫.
- **액션**: 현재 작업 레포에서 `npx repomix@latest --compress` 1회 실측 — 전체 vs 압축 토큰 수를 기록해 볼트 자체 수치로 만들기(현재 존재하지 않는 유일한 데이터).

## 관련 페이지
- [[코드-중간표현]] — `--compress`가 만드는 "클래스 · 함수 시그니처 목록" 등급
- [[Claude-Code-워크플로우]] — 레포 패킹이 붙는 코드 리뷰 · 리팩터링 워크플로
- [[바이브코딩]] — 컨텍스트 예산 관리 영역
- [[에이전트-스킬]] — MCP 서버 모드(에이전트 도구 호출 축)
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/yamadashy/repomix
- 검증: 볼트 GitHub API 실측 2026-12-08 — ★29,727(수집기 29,727 정확, 대차 0) · MIT · 생성 2024-07-13 · push 2026-12-06 수집기 일치
- 신뢰도: ⭐⭐⭐ (★3만 · 2.4년 활성 · 라이선스 확인 — 단 압축률 수치 0건 · 본문 직접 판독 미실시)
- 한계: `--compress` 절감률 미측정 — 볼트 실측 전에는 "수치 없음" 상태로 인용해야 한다. 토큰 카운트 기준(토크나이저 종류) 미확인
