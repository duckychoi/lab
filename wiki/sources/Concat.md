---
title: "Concat — MCP로 에이전트가 직접 컷 편집을 실행하는 로컬 영상 편집기. 도구 스키마는 엔진 타입에서 자동 생성된다"
type: source
domain: video-saas
tags: [video-saas, ai-news, github-trending, mcp, local-processing, video-editing, agent-tools, agpl, 자기제한-명시]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# jub0t/Concat — MCP 서버 내장 로컬 영상 편집기

**URL**: https://github.com/jub0t/Concat
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **27,044**(수집기 27,042 대비 **+2 드리프트**) · fork **3,344**(**완전 일치**) · **AGPL-3.0** · Rust · created **2026-08-25**(약 3.5개월) · pushed 2026-12-12 · open issues **343**(이슈밀도 1.27%) · 오늘 **+284**

> [!insight] 핵심 인사이트 — **"편집기를 에이전트의 도구로 내리는" 층이 오픈소스 데스크톱 앱에서 먼저 나왔다**
> `concat --mcp` 로 MCP 서버가 앱 안에서 기동되고, 에이전트는 **창(UI)이 쓰는 것과 같은 편집 명령**으로 프로젝트 생성→미디어 임포트→컷 편집→자막→키프레임→내보내기를 수행한다. 🏆 **볼트가 수집기가 안 읽은 `docs/MCP.md`(5,437B) 전문을 확보**: 도구 **약 40개 · 11 영역**(projects/reading/media/editing/picture/titles/keyframes/edit_apply/templates/export/looking)이며, 두 설계 포인트가 벤치마킹 가치가 있다 — ① **`edit_apply` 캐치올**: 어떤 편집 명령이든 "하나의 undo 스텝"으로 묶어 실행 — 도구 폭발 없이 완전성을 확보하는 패턴. ② **`preview_frame`**: 합성된 프레임을 이미지로 반환 — 에이전트가 **자기 편집 결과를 눈으로 검증하고 고치는 피드백 루프**가 프로토콜에 내장돼 있다.
> 📌 ③ **도구 인자 스키마가 Concat API 의 타입에서 자동 생성**된다(*"their argument schemas are generated from the Concat API's own types"*) — 엔진이 바뀌면 도구 설명·제한이 따라가는 단일 출처 설계.

## 보안·동시성 모델 — window / headless 이중 모드

- **`window` 모드**(설정 > Automation > Scripts and apps 켬): 화면의 창 서버를 경유. **에이전트는 화면에 떠 있는 프로젝트를 열거나 저장으로 덮을 수 없고**, 내보내기는 사용자 것과 순서를 기다림. *"당신이 편집하는 동안 더 안전한 방법"*이라 문서가 명시.
- **`headless` 모드**: 창 없이 엔진을 직접 구동. **`concat.lock` 으로 프로젝트 폴더를 잠가** 창이 연 프로젝트는 에이전트 접근을 거부(상호 배타).
- **파일 경로 제한**: 에이전트의 쓰기는 홈 폴더 아래로 제한, `CONCAT_MCP_ROOTS` 로 확장. 토큰은 사용자 전용 `automation.json` 에 저장.
- 🔴 **live mode 미구현**: 사용자가 보고 있는 프로젝트를 에이전트가 같이 편집하는 것은 **계획(#337)** — 공개 문서가 미구현 경계를 명시 → [[자기제한-명시]].

> [!warning] 🔴 라이선스 — **AGPL-3.0 은 서비스 내장 시 검토 대상**
> 강한 카피레프트. 내 SaaS 파이프라인에 **서비스 구성요소로 통합하면 네트워크 소스 공개 의무**가 발생할 수 있다 — 12-12 배치 [[VoiceStudio]](AGPL-3.0, 볼트 배치 유일 강한 카피레프트)에 이어 2번째 사례. **개인 파이프라인·내부 자동화에는 제약 없음.** ② 🔴 **성능·품질 수치 0건** — 4K60 AV1 내보내기 속도, AI 기능(자막·TTS·음성 복제·배경 제거) 품질 모두 미제시. ③ AI 모델은 **설정에서 1회 다운로드 후 오프라인** 실행 — 모델 출처·라이선스는 README 미상세(⬜).

## 도메인별 추출 (video-saas)

- **기능 벤치마킹**: 내 파이프라인에 구현하려면 — **MCP 계층 자체는 복제 가능**: stdio + newline-delimited JSON-RPC 2.0, `tools/list`·`tools/call`·진행 알림·`notifications/cancelled`, **구형 handshake 4종(2024-11~2025-11)까지 동시 지원**하는 클라이언트 호환 포용은 그대로 이식할 설계. 반면 **엔진(Rust·4K AV1·음성 복제)은 고난도** — 오픈소스 편집 엔진을 갖다 붙이는 편이 현실적. 🔴 성능 수치가 없어 벤치 비교는 불가.
- **워크플로우 시퀀스**: `project_create` → `media_import` → `clips_add_sequence`·`clip_trim`·`clips_split` → `title_add`·`captions_add` → `keyframe_set` → `export_start` → `export_wait`(진행 알림) — 에이전트 편집 루프의 표준 시퀀스가 도구 네이밍에 그대로 드러난다.
- **경쟁 우위 빈틈**: 클라우드 영상 SaaS가 과금·API 키를 전제로 하는 동안 **"무료 + 전부 로컬 + 에이전트 제어 가능"** 조합은 다른 축 — 특히 `--mcp headless` 로 **창 없는 서버형 편집**이 가능하므로 파이프라인 노드로 쓸 수 있다. 갭: 모델 품질 수치 부재 + live mode 부재.
- **크리에이터 갭**: 사용자가 원하는 것("AI가 알아서 편집")과 도구가 주는 것(명령 단위 도구) 사이에는 여전히 에이전트의 편집 지휘력이 필요 — 이 갭을 메우는 하네스가 차별화 자리.

## 관련 페이지
- [[After-Effects-MCP]] — "에이전트가 편집 SW를 구동"하는 동일 패턴의 선행 개념
- [[video-shotcraft]] · [[OpenMontage]] · [[CineMobile]] — 영상 편집 자동화 계열
- [[자기제한-명시]] — live mode 미구현·모델 출처 미상세 자인 · [[VoiceStudio]] — AGPL-3.0 선례
- [[khazix-skills]] · [[PraisonAI]] · [[ollama]] · [[TokenEconomizer]] — 같은 배치 GitHub 소스

## 원본
- 출처: https://github.com/jub0t/Concat
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★27,044(수집 27,042 **+2**) · fork 3,344 **일치** · AGPL-3.0 ✓ · Rust ✓ · created 2026-08-25 · pushed 2026-12-12 · open issues 343 — **대차 0건(드리프트 +2 이내)**
- 확인 범위: ✅ **docs/MCP.md 전문 5,437B 열람** — 🔴 **수집기 미열람 구간을 볼트가 확보**(도구 목록 11영역·모드·잠금·프로토콜). README 본문은 수집기 판독(앞 6천 자) 상속 · 🔴 미실행(설치·내보내기 미측정) · MCP 도구 실동작 미검증
- 신뢰도: ⭐⭐⭐ **medium** — 메타 완전 일치 + MCP 문서 전문 확보 · **성능·품질 수치 0건**, AI 모델 출처 미상세
