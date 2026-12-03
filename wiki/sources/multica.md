---
title: multica-ai/multica — 오픈소스 매니지드 에이전트 플랫폼
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-platform, managed-agents, team-workflow, coding-agent, security, release-trigger]
created: 2026-04-11
updated: 2026-12-03
sources: []
reliability: medium
---

# multica-ai/multica

> [!insight] 핵심 인사이트 (2026-12-03 갱신 — v0.14.0 보안 릴리스)
> 코딩 에이전트를 "팀원처럼" 운용하는 매니지드 플랫폼(Go · ★58,932 — 04-14 ★11,700 → 05-25 ★32,822 → 12-03, 약 7개월 +47K). **v0.14.0(12-02)은 릴리스 트리거 ④(보안 경계 우회 수정)+①(브레이킹) 동시 성립**: PR #11790(11-29 병합 · 215파일 +14,097행)이 "에이전트 실행 권한 = 관련 사람 중 최소 권한" 원칙을 구현 — 태스크 토큰 실행은 **런타임 소유자 · 에이전트 소유자 · 트리거한 사람 · 책임자 중 가장 낮은 역할로 상한**, 사람이 트리거하지 않은 실행은 member로 제한, 머신 자격증명의 워크스페이스 설정·MCP 라이브러리·에이전트 권한/시크릿 필드 접근 거부, **탈퇴 멤버가 시작한 작업 재전달 차단**(PAT 캐시 재적재 경쟁 조건 수정 포함), 인증 코드 HMAC 저장·코드당 5회·연속 10회 실패 15분 잠금, CLI 콜백 루프백 제한, Google OAuth `state` 1회용. 에이전트 `custom_env`·`custom_args`·`mcp_config`를 **AES-256-GCM(KMS 래핑 데이터 키)으로 저장 시 암호화** + 키 무중단 교체 `rekey_secrets`.

## 2026-12-03 — v0.14.0 릴리스 (트리거 ④+① 성립 배치)

- **트리거 ④(보안 경계 우회 수정)**: PR #11790 *"harden auth, encrypt agent secrets at rest, and rotate integration keys"* — merged 11-29T11:07Z · 215 files **+14,097 −965**. 볼트 PR 원문 직접 확인: *"An agent run never acts with more authority than every person behind it, and nothing a departed member started keeps running."*
- **트리거 ①(브레이킹)**: PR #11872 *"remove Cloud Runtime node proxy, dialog and mcn_ auth"* — merged 12-01T11:05Z · 94 files +688 **−3,777**. `/api/cloud-runtime/*` 라우트 그룹 삭제 · `mcn_`(Cloud Node) 토큰 인증 중단(상류 API 폐지 때문, Cloud Billing은 유지) · 마이그레이션 757–760 추가. 직전 릴리스 v0.13.0은 11-25.
- 🔴 **셀프호스팅 업그레이드 주의**: KMS 키 · 신규 환경변수(`MULTICA_DATA_KEY_KMS_KEY_ID` 등) 준비가 필요한 릴리스 — 암호화 마이그레이션 선행.
- 🏆 **설계 참고 사례**: "에이전트 권한 = 관련 사람 중 최소 권한" + "떠난 사람의 작업은 죽는다" — 자체 에이전트 플랫폼 권한 모델의 참고 원칙. 에이전트를 조직 구성원으로 다루는 플랫폼이 **구성원 퇴장 시의 권한 정리**까지 설계에 넣은 점이 "팀원처럼"의 실체.

## 라이선스 (12-03 원문 확인 — 이전 기록에 없던 정보)

- LICENSE 원문: **"Multica License" = Apache-2.0 전문(Part II) + Part I 추가 조건**. API `spdx_id`는 `NOASSERTION`.
- 추가 조건: **제3자 호스팅 서비스 제공 · 임베드는 상용 라이선스 필요**, `server/ee/` · `packages/ee/`는 별도 상용 라이선스.
- **제작사 = Index Labs (Hong Kong) Limited**(수집기 미기재 — 볼트 LICENSE 원문에서 신규 확인).
- [[메타데이터-부재-추론]] 유형: `NOASSERTION`이지만 실체는 "Apache-2.0 + 제한" — [[openclaw]]·[[TileLang]]처럼 순수 MIT 착시가 아니라 **실제 제한이 있는 서비스 라이선스**.

## 도메인별 추출 (ai-news 템플릿)

- **신뢰도**: ⭐⭐ — ★58,932 (2026-12-03 · fork 7,762 · open issues 2,253 · created 2026-01-13 · pushed 12-03T09:11Z)
- **즉시 활용**: PARTIAL — 권한 모델·시크릿 암호화 설계는 참고 가능, 자체 도입은 셀프호스팅 마이그레이션(KMS) 검토 필요
- **6개월 영향력**: 에이전트 실행 권한의 "사람 기준 상한" 모델이 에이전트 플랫폼 표준이 될 가능성 — 오픈소스에서 이 원칙을 PR 하나로 구현한 선례
- **대체 관계**: GitHub Copilot Workspace / Devin과 경쟁 구도 유지
- **허와 실**: ★은 "관심"이고 "팀원처럼"의 실체는 **퇴장 권한 정리 + 최소 권한 상한** 같은 운영 안전 설계에서 나온다 — 보안 릴리스가 0.x 성숙의 지표
- **액션**: 권한 모델 문서 검토(설계 참고)

## 관련 페이지

- [[AI-에이전트-프레임워크]] · [[하네스-설계-축]] — 에이전트 실행 권한 계층
- [[superpowers]] · [[hermes-agent]] — 에이전트 스킬/메모리 축
- [[메타데이터-부재-추론]] — NOASSERTION 라이선스 판독 사례

## 원본

- 출처: https://github.com/multica-ai/multica
- 스타: 58,932 (2026-12-03 볼트 API · 수집기 58,930 대비 +2 자연 드리프트) — 04-14 ★11,700 → 05-25 ★32,822 → 12-03
- 릴리스: v0.14.0 12-02T09:50Z · v0.13.0 11-25 · v0.12.1 11-23 (볼트 API 전건 확인)
- 신뢰도: ⭐⭐
