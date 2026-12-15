---
title: Google
type: entity
domain: ai-news
tags: [ai-news, organization, bigtech, ai-agent, gemini, google-cloud]
created: 2026-07-02
updated: 2026-12-15
sources: [agents-cli.md, gemini-cli.md, cellgemma-e4b.md, magenta-realtime-3.md, harness2.md]
reliability: high
---

# Google

> [!update] 2026-09-03 — **TimesFM 3.0 공개** · 에이전트 일색 배치에서 유일한 비-LLM 축
> [[TimesFM]] GitHub ⭐**30,397**(포크 2,907 · 이슈 236 · Apache-2.0 · 트렌딩 **2위** · 푸시 2026-09-02), 신모델 **`google/timesfm-3.0-pytorch`**(생성 2026-08-24 · DL **46,862** · 좋아요 315 · **331M** · 라이선스 **`other`**) — 전량 API 실검증.
> ⚠️ **코드와 가중치의 라이선스가 다르다** — 레포는 Apache-2.0인데 모델은 `other`다. 볼트 09-02 규칙(*라이선스는 배지가 아니라 원문으로*)이 **한 프로젝트 안에서도 층이 갈릴 수 있음**을 보여준다.
> 📌 **331M**은 같은 배치 [[GLM-5.3]] 753B의 **2,275분의 1**이다. Google은 시계열에서 **스케일이 아닌 배포 가능성** 축으로 간다 → [[시계열-예측-파운데이션-모델]] 참조.
> ⚠️ **2.5가 3.0보다 다운로드가 많다**(55,036 vs 46,862) — 세대 교체 미완. 성능 벤치는 **미확인**.

> [!insight] 핵심 인사이트
> Gemini·Gemma 모델군과 Google Cloud를 축으로, **코딩 에이전트를 겨냥한 도구·명세를 잇따라 오픈소스로 배포**하는 전략이 뚜렷하다. 이 위키에는 [[agents-cli]](코딩 어시스턴트로 GCP 위 AI 에이전트 생성·평가·배포하는 CLI, ADK 기반)와 [[design-md]](Google Labs 코딩 에이전트용 디자인 명세)로 등장 — 둘 다 "Claude Code·Codex 같은 코딩 에이전트 안에서 불리도록" 설계돼, *에이전트 툴체인 표준을 GCP로 끌어오려는* 일관된 움직임. [[Gemma-4-12B]] 계열은 [[gemma-4-12B-coder-GGUF]]·[[gemma-4-12B-agentic-GGUF]]처럼 커뮤니티 로컬 파인튜닝의 베이스로도 확산 중.

## 관련 소스
- [[agents-cli]] — ADK 기반 GCP AI 에이전트 배포 CLI (Apache 2.0)
- [[design-md]] — Google Labs 코딩 에이전트용 비주얼 아이덴티티 명세

---
## 🔴 2026-09-07 — TimesFM 3.0 가중치의 라이선스가 **비상업**으로 확정됐다

[[timesfm-3.0-pytorch]] HF API 실측: `license: other` → **`license_name: timesfm-non-commercial-license-v1.0`**

> [!warning] 코드와 가중치의 라이선스가 다르다 — 도입 시 결정적 제약
> - **코드**(google-research/timesfm ⭐30,397): **Apache-2.0** → 상업 이용 가능
> - **가중치**(timesfm-3.0-pytorch): **비상업 전용** → **상업 이용 불가**
>
> 09-03에는 *"라이선스 `other`"* 로만 확인됐던 것이 이번에 정체가 밝혀졌다. **Apache-2.0 레포만 보고 "쓸 수 있다"고 판단하면 틀린다.** [[MiniMax-H3]]·[[anthropics-skills]]·[[VoiceStudio]] 에서 반복된 **2층 라이선스 함정의 네 번째 사례**이며, 이번엔 제약이 **가중치 쪽**이다.

> [!insight] 세대 교체는 **4일 만에 완료**됐다
> 3.0 DL **46,862(09-03) → 144,455(09-07, +208.3%)**, 2.5 는 55,036 → 60,209(+9.4%). **3.0/2.5 비율 0.85배 → 2.40배.** 09-03에 남긴 미해결 질문 종결. → [[시계열-예측-파운데이션-모델]]
> ⚠️ **단 모델 카드에 벤치마크 수치가 여전히 없다** — 채택은 확인됐고 성능은 **2회 연속 미확인**.

## 관련 페이지
- [[Google-Labs]]
- [[Gemma-4-12B]]
- [[gemma-4-12B-coder-GGUF]]
- [[Claude-Code-워크플로우]]
- [[ai-news]]

## 원본
- 조직: Google (Google Cloud · Google Labs · DeepMind)
- 관련 활동: Gemini·Gemma · Agent Development Kit(ADK) · 코딩 에이전트용 오픈 도구
- 신뢰도: ⭐⭐⭐ (공식 빅테크)

## 🔄 2026-10-25
- [[gemini-cli]] — ★108,310 · README 첫 줄에서 자기 대체 공지(*"replaced by Antigravity CLI on June 18th, 2026"* · *"not been optimized for Gemini 4 Argon"*) · 당일 푸시는 계속 ⇒ 지표는 신선, 제품 지위는 레거시

## 🔄 2026-11-14
- 🆕 [[modern-web-guidance-src]](GoogleChrome · ★5,174) — 코딩 에이전트용 웹 표준 가이드 스킬 · 자체 eval 표(무가이드 52–60% → 가이드 82–96%) · 텔레메트리 기본 켜짐.
- 🆕 [[embeddinggemma-2]](Google DeepMind · dl30 517,987) — 740M 4모달 임베딩 · 텍스트 다국어는 전작과 동급(+0.21), 코드 +9.92 · 128d 는 텍스트 전용. apache-2.0 · 게이트 없음.

## 🔄 2026-11-16
- 🆕 [[elephant-goldfish-model]] — ★20,023 · Apache-2.0 · 문맥 가진 작성자(Elephant) + 문맥 없는 검토자(Goldfish) 설계 리뷰 플러그인 · Claude Code/Codex/Antigravity 지원 · "Google 공식 지원 제품 아님" · 효과 측정 0.
- 🔄 [[chrome-devtools-mcp]] — 도구 63개 · **사용 통계 기본 수집**(Google) · CrUX 전송 — 끄는 플래그 2개.
- [[gemma-4-31B-it-ARA-heretic-GGUF]] — Gemma 4 31B 거부 제거 파생 GGUF(dl 14.9만). 원본 카드 하단 벤치 표는 Google Gemma 4 카드 차용.

## 2026-11-19 갱신
- [[paper-orchestra]] (google-research · ★4,669 · Apache-2.0) — 연구 자료 → 투고용 LaTeX 원고 멀티에이전트. 사람 평가 승률 차 문헌조사 50–68% · 전체 14–38%(자체 벤치 · 데이터 미공개). 11-16 [[elephant-goldfish-model]] 에 이은 Google 의 "글쓰기 · 리뷰 에이전트" 2연속.

## 🔄 2026-12-07
- 🆕 **[[cellgemma-e4b]]** (dl30 14,517 볼트 실측 · ♥672 · Apache-2.0) — Gemma 4 E4B를 단일세포 RNA로 특화(유전자 2만 개를 단일 토큰으로 어휘 282K 확장). 도메인 토큰 확장 사례로 참고 — 볼트 관심 영역 밖(계산생물학), ai-news 유지 판정. 카드의 비교 대상이 평균 이동 기준선 하나뿐임을 명시([[자기제한-명시]] 긍정).

## 🔄 2026-12-12
- 🆕 **[[magenta-realtime-3]]** (Google DeepMind · dl30 **10,158** · ♥386 · 가중치 CC-BY-4.0/코드 Apache-2.0 · 비게이트 · created 2026-12-07 — 볼트 HF API 실측, 수집기와 **정확 일치**; 2.3B는 카드 표기) — 음악 생성이 "스타일 프롬프트 구동"(이전 Magenta RealTime 1·2 — **볼트 미보유 ⬜**)에서 **실시간 오디오 입력을 듣고 동기화된 반주 생성**으로 이동. SpectroStream(48kHz 스테레오) + MusicCoCa 스타일 임베딩 + 2.3B 스트리밍 인코더-디코더. 역할 지정(bass/drums/other) 인터페이스. 🟡 **정량 벤치·지연 수치 0건** — "온디바이스 실시간" 주장의 기기 사양 미기재([[한정어-탈락]] 판정 대기). 라이브 잼 용도 — BGM 일괄 생성과는 성격 다름. 같은 배치 오디오 축: [[cohere-transcribe-2.0]](STT) · [[Kokoro-82M]](TTS).

## 🔄 2026-12-14 — [[medgemma-2]] 2종 수록: 의료 도메인 Gemma 크기 래더
- 🆕 **[[medgemma-2]]** (E4B-it dl30 13,744 · ♥840 / 26B-A4B-it dl30 12,527 · ♥924 — 볼트 HF API 실측, 수집기와 전부 정확 일치) — 의료 특화 Gemma 4 계열 **소형(E4B ~8B) + MoE 대형(26B/활성 4B 추정) 쌍 동시 공개**. 라이선스 Health AI Developer Foundations(비표준) · 게이트=auto.
- 📌 [[cellgemma-e4b]](12-07 · 단일세포 RNA)에 이은 **의료 도메인 특화 Gemma 3번째·4번째** — Google이 도메인 특화를 "1개 특화 모델"이 아니라 **크기 래더(소형 온디바이스→대형 MoE)**로 출시하는 패턴 관측. 같은 배치 [[LingSante-3.1-flash]](inclusionAI · 560B 의료 MoE)와 산업 전체의 "의료 특화 오픈웨이트" 동시 도착.
- 게이트 경위: 12-12까지 카드 401 보류 → 12-13 볼트 HTTP 200 확인 → "다음 배치 1순위" 지정 → 12-14 수록(판정→수집 이행 2번째 완주).

## 🔄 2026-12-15 — [[harness2]]: Google Research의 하니스 자기최적화 (★28,898)
- 🆕 **[[harness2]]** (Google Research · ★28,898 볼트 GitHub API 재확인 · Apache-2.0) — 에이전트 하니스(프롬프트·툴·제어 코드)를 편집 가능 컴포넌트 8개로 공개하고, **정답 피드백 없이 변형 간 대비 측정**만으로 최적화하는 Propose–Probe–Compose. WorkBuddy +11.5 · JobBench +4.5 · LAB +11.8%p(자사 벤치). 무인증 로컬 데모(`harness2-demo --k 2`) 제공 — 볼트에서 **즉시 실행 가능**. "Public benchmark rubrics may be accessible online" 자인([[자기제한-명시]]). 📌 [[하니스-자기최적화]] 신설의 근거 표본 — [[paper-orchestra]](11-16 · 연구 에이전트)에 이은 Google Research의 에이전트 인프라 연구 2연속. 볼트 보유 Google 레포 중 ★ 기준 TimesFM(30,397) 다음 2위. 🔴 벤치 수치는 자사 벤치 — 제3자 재현 없음.
