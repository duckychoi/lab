---
title: "inbox-zero — Gmail/Outlook 배경 AI 메일 비서 + 오픈소스 메일 클라이언트: 자연어 규칙·답장 초안·Reply Zero·일괄 구독해지·Meeting Briefs·Slack/Telegram 조작, gmail.modify 스코프 위임이 전제 — 3.4년 레포의 연식형 급상승(★13,380 · LICENSE 파일 AGPL-3.0 · GitHub API NOASSERTION)"
type: source
domain: ai-news
tags: [ai-news, email-assistant, gmail, outlook, telegram, self-hosting, agpl, oauth-scope, 계수기-배수, personal-agent]
created: 2026-12-14
updated: 2026-12-14
sources: [https://github.com/elie222/inbox-zero]
reliability: medium
---

# inbox-zero — elie222/inbox-zero

**URL**: https://github.com/elie222/inbox-zero
**지표**: ★**13,380**(볼트 GitHub API 실측 2026-12-14 · 수집기와 정확 일치 · 당일 +32) · TypeScript · 라이선스 GitHub API NOASSERTION — **LICENSE 파일 선두부는 GNU AGPL-3.0 전문과 일치**(전체 미판독, 변형 조항 가능성) · 생성 2023-07-12(**3.4년 레포 — 연식형 급상승**, [[계수기-배수]] 관찰) · push 당일 · 스택 Next.js·Prisma·Turborepo·shadcn/ui · 셀프호스팅 Docker + Node v24+

## 핵심 인사이트
> [!insight] **"메일함을 에이전트 작업 영역으로 위임하는 3.4년차 오픈소스 — 'Fyxer의 오픈소스 대안, 더 커스터마이즈 가능하고 안전하다'가 자기 표방"**
> README 구조: **두 파트가 각자 독립 동작** — (1) **AI 메일 비서**(Gmail/Outlook 계정에서 배경 동작): 자연어 규칙("plain English로 AI에게 메일함 처리 방식을 설명"), 톤·스타일을 학습한 답장 사전 초안, **Reply Zero**(답장할 메일 + 답장 대기 추적), Bulk Unsubscriber(안 읽는 메일 일괄 구독해지·보관), Bulk Archiver, Cold Email Blocker, Email Analytics, **Meeting Briefs**(메일+캘린더에서 회의 전 개인화 브리핑), Smart Filing(첨부파일 → Google Drive·OneDrive 자동 저장), **Slack·Telegram 통합**(그 앱을 떠나지 않고 메일함 조작). (2) **메일 클라이언트**: split inbox·다계정 통합·팀 코멘트 — 웹·데스크톱(Electron)은 오픈소스, **iOS 네이티브 앱은 비공개**("not open source yet", 단 셀프호스트 서버 URL 연결 가능), Android는 구형 React Native. 셀프호스팅은 `npx @inbox-zero/cli setup` 원라이너. 로컬 개발 환경은 LLM 에뮬레이터·메일 프로바이더 에뮬레이터까지 동봉하며 **"AI 응답은 canned — 모델 품질 평가 목적 아님"** 을 정직하게 명시.

> [!warning] gmail.modify 스코프 — 메일함 읽기·수정 위임이 전제 조건
> 권한 스코프는 README에 없고 **공식 문서(docs.getinboxzero.com/hosting/google-oauth.md 판독 2026-12-14)에 명시**: 핵심 4개 — userinfo.profile · userinfo.email · **gmail.modify** · gmail.settings.basic. 옵션은 contacts(기능 플래그 `NEXT_PUBLIC_CONTACTS_ENABLED=true`일 때만) · calendar.readonly · calendar.events · calendar.freebusy. gmail.modify는 Google 정의상 메일 읽기·수정 권한(즉시 영구 삭제 제외) — 셀프호스팅이라 해도 **메일 전체 위임에 가까운 스코프를 그대로 부여하는 구조**. 볼트 운영 환경(텔레그램 봇)과의 접점인 Telegram 조작은 매력적이나 도입 전 계정 권한 범위 검토가 선행. 라이선스: GitHub API spdx_id NOASSERTION이나 LICENSE 파일 선두 300바이트는 AGPL-3.0 전문과 일치 — 전체 파일 미판독이므로 변형 조항 가능성을 열어두고 인용.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★13,380·당일 +32 — 수집기와 일치. 생성 2023-07-12의 3.4년 레포가 당일 +32로 오르는 것은 [[계수기-배수]]가 잡는 **연식형 급상승** 패턴(오래된 프로젝트의 재점화 — 신작 급상승과는 다른 궤적). README·공식 OAuth 문서 직접 판독 완료.
- **즉시 활용**: **중간** — 셀프호스팅 CLI가 마련돼 있으나 Gmail/Outlook 계정 위임이 전제이고 스코프가 넓다(위 warning). 볼트는 텔레그램 봇 기반 운영이라 **Telegram 통합 하나가 부분 접점**. 단 AGPL-3.0(파일 선두부 확인) — 조직 내 서비스화 시 조항 검토 필요.
- **6개월 영향력**: "메일함 = 에이전트 작업 큐" 프레임은 개인 에이전트의 가장 자연스러운 진입점 중 하나 — Meeting Briefs(메일+캘린더 컨텍스트의 사전 브리핑)는 에이전트가 회의 전 준비를 대신하는 초기 사례. 호스티드(Fyxer·Superhuman 대안 표방)와 셀프호스트를 동시에 여는 이중 모델이 유지되는지, 3.4년차 레포의 재점화가 며칠 급상승인지 6개월 지속인지가 관전 포인트.
- **대체 관계**: Gmail 기본 필터·자동 응답과는 위임 범위가 다르다(자연어 규칙 + 초안 작성 + 대기 추적). 볼트의 텔레그램 봇 워크플로우와는 "조작 채널"이 겹쳐 **부분 대체** 관계. Superhuman·Fyxer의 오픈소스 대안이라는 포지셔닝은 자기 표방.
- **허와 실**: **실** — OAuth 스코프를 공개 문서로 명시하고, 옵션 스코프는 기능 플래그로 게이트(contacts는 OFF면 기존 계정도 핵심 기능 계속 사용 가능), 로컬 개발의 "AI 응답은 canned" 명시. **허** — "24/7 AI email assistant" 슬로건 대비 분류·초안 품질의 객관 수치는 README에 전무, iOS 앱 비공개는 "오픈소스" 완결성의 한계, 호스티드판 유료 기능 분리 목록은 README에 없음.
- **액션**: (1) 도입 검토 시 gmail.modify 부여를 전용 테스트 계정으로 제한 (2) Telegram 통합이 볼트 봇 워크플로우와 겹치는 기능인지 소규모 실험 (3) AGPL-3.0 전체 조항과 셀프호스팅 사용 형태의 정합성 확인 후 재평가.

## 관련 페이지
- [[elie222]] — 제작자
- [[계수기-배수]] — 3.4년 레포 연식형 급상승 관찰 축
- [[AI-에이전트-프레임워크]] — 배경(background) 에이전트 축
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/elie222/inbox-zero
- 검증: 볼트 GitHub API 실측 2026-12-14 — **★13,380 · TypeScript · 생성 2023-07-12 · push 당일**(수집기 값과 정확 일치 · 당일 +32) · license API 확인 → spdx_id NOASSERTION, LICENSE 파일 선두부는 GNU AGPL-3.0 전문과 일치(2026-12-14 판독 · 전체 미판독) · 볼트 README 판독 2026-12-14 · OAuth 스코프는 공식 문서 docs.getinboxzero.com/hosting/google-oauth.md 직접 판독 2026-12-14
- 신뢰도: ⭐⭐ (README·OAuth 스코프 문서 직접 판독 · LICENSE 전체 미판독 · ★13,380 · 당일 +32 · 3.4년 레포)
- 한계: 메일 분류·답장 초안 품질의 객관 수치 부재(README에 벤치 없음) · Microsoft Graph 쪽 스코프 상세는 미판독 · 호스티드판과 셀프호스트판의 기능 차이(premium 체크 등) 전체 목록 미확인 · Telegram·Slack 통합의 구현 세부(읽기 전용인지 쓰기 포함인지)는 README 수준에서만 확인
