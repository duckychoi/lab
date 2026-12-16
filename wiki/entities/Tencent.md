---
title: Tencent
type: entity
domain: ai-news
tags: [ai-news, tencent, agent-infra, sandbox, hunyuan, browser-automation, entity]
created: 2026-07-04
updated: 2026-12-16
sources: [teamai-cli.md, CubeSandbox.md, Multi-Layer-Agent-Red-Teaming.md, Distribution-wise-Rewards.md, Hy3.md, TencentDB-Agent-Memory.md, BrowserSkill.md, WeVisForensics.md, WeMM-Video.md, Hy4-flash-GGUF.md, DiffusionPOND.md, CodeV.md, JiT-World.md]
reliability: high
---

# Tencent (텐센트)

> [!insight] 2026-09-18 추가 — [[BrowserSkill]]: **에이전트에게 브라우저를 주지 않고 탭만 빌려준다**
> ★**4,740**(볼트 API 실측 · raw 4,735 드리프트 +5) · fork 335 · **MIT** · 2026-06-22 생성 · **당일 커밋(09-18 09:09)**
> 🎯 **상대속도 27.5%(당일 +1,302) = 볼트 관측 최상위권** — 09-17 최고 [[Octop]](12.61%)의 **2.2배**. 텐센트 레포가 두 배치 연속 상대속도 상위다.
> **발명은 자동화가 아니라 소유권 분리**: `bsk` CLI → 로컬 데몬 → 크롬 확장 3단 경유로 에이전트를 **별도 Agent Window에 격리**하고 사용자 탭은 **명시적으로 빌린 뒤 반납**한다. **에이전트가 브라우저와 직접 통신하는 경로가 없다.**
> 🎯 **[[에이전트-웹접근]] 3노선 중 지문 위조가 원리적으로 불필요한 유일한 노선** — [[camofox-browser]]·[[CloakBrowser]] 가 위조로 접근 층을 풀었다면 이쪽은 **진짜 세션을 빌린다.**
> 🔴 한정어 보존: Chrome·Edge**만** 지원, Firefox는 계획. *"other Chromium-based browsers are **expected to work**"* = **지원이 아니라 예상**이다 → [[한정어-탈락]]
> 🔴 벤치 수치 0개(366행) · **탭 반납 강제 구현 미확인**(볼트·수집기 모두 못 봄)
> 📌 텐센트 패턴 재확인: [[CubeSandbox]](샌드박스) · [[Octop]](채널·백엔드 교체) · 이번(브라우저 격리) — 🎯 **셋 다 "에이전트를 무엇으로부터 떼어놓을까"** 다. 이 회사는 **능력이 아니라 경계를 만든다.**


> [!insight] 2026-08-26 — **실배포 증거를 동반한** 멀티모달 임베딩 오픈 릴리스 ([[WeMM-Embedding]])
> `WeMM-Embedding`(HF 데일리 **2위**·업49·저자 6인·arXiv 2608.24053·**초록 원문 실검증**·가중치·코드 공개 https://github.com/Tencent/WeMM-Embedding)이 관측됐다.
> **2B/4B/9B** 계열로 텍스트·이미지·비디오·시각문서·인터리브 입력을 지원하고 **출력 차원이 가변**이다. **2B가 기존 최상위 8B 오픈소스 베이스라인을 MMEB-v2에서 추월**하고 **9B가 전체 80.6으로 SOTA**.
> **Tencent 노선의 특징이 여기서 선명해진다 — 공개 벤치 점수가 아니라 배포 면적을 근거로 낸다.** 위챗 **채널스·공식계정·모먼트·이커머스**에 실배포됐고, **사내 26개 태스크 벤치 개선 + 온라인 A/B 14건 일관 개선**을 보고한다. 볼트에 쌓인 임베딩·검색 소스 중 **프로덕션 트래픽 증거를 제시한 드문 사례**이며, 앞서 기록한 [[CubeSandbox]](에이전트용 경량 샌드박스)와 함께 *"사내에서 쓰던 것을 열어 내보내는"* 패턴으로 일관된다.
> ⚠️ **사내 26태스크·A/B 14건의 수치가 원문에 없다**("substantial"·"consistent"라는 정성 서술뿐). **학습 데이터(curated data)는 비공개**라 2단계 레시피 재현은 불가. 한국어 성능 미검증.


> [!insight] 2026-09-10 — 에이전트 **설정 배포**까지 내려왔다 ([[teamai-cli]])
> `teamai-cli`(⭐**3,387**·당일 +556·TypeScript)는 skills/rules/MCP/docs를 공유 git 레포에 두고 **`push → MR 리뷰·머지 → SessionStart 훅이 pull`** 로 배포하는 하네스 동기화 도구다. **에이전트 설정에 코드리뷰를 붙인다**는 발상.
> → Tencent 패턴이 한 칸 더 내려왔다: 실행 런타임([[CubeSandbox]]) → 보안([[Multi-Layer-Agent-Red-Teaming]]) → 모델·메모리([[Hy3]]·[[TencentDB-Agent-Memory]]) → **설정 배포**([[teamai-cli]]). 에이전트 스택의 **거의 모든 층**을 채웠다.
> ⚠️ **완성도는 낮다** — 3층 중 **2층이 beta**(Team Context·Team Improvement), 지원 11종 중 **전체 커버리지는 5종뿐**, 벤치마크 없음.
> 🔴 **볼트가 raw 판정을 반증한 건**: raw는 *"실제 LICENSE는 Tencent 자체 라이선스"* 라 했으나 **LICENSE 원문은 MIT 전문을 그대로 싣는다**. GitHub `NOASSERTION` 은 Tencent 인사말 2줄이 자동탐지를 깨뜨린 결과였다 → [[파생표기-함정]]

> [!insight] 핵심
> Hunyuan(HY) 모델군·클라우드·에이전트 인프라를 보유한 중국 빅테크. 위키 맥락의 신규 신호는 **에이전트용 경량 동시성 샌드박스 [[CubeSandbox]]**(TencentCloud) — "LLM이 생성한 코드를 안전·병렬 실행"이라는 에이전트 스택의 숨은 병목을 겨냥. 앞서 [[HY-Embodied]]·[[HY-World-2.0]]·[[MegaStyle]] 등 모델·데이터 쪽 기여와 함께, 에이전트 **실행 런타임**([[CubeSandbox]])에 이어 **에이전트 보안**([[Multi-Layer-Agent-Red-Teaming]], AI-Infra-Guard)까지 확장 — "코드 실행+공급망 감사"로 에이전트 인프라 양면을 채우는 포지션.

> [!note] 2026-07-09 추가 — Hunyuan 오픈 모델 + 로컬 메모리 동시 배출
> 하루에 모델과 도구를 나란히 공개: **[[Hy3]]**(Hunyuan Hy3, 295B/21B 활성 MoE·256K·Apache 2.0, "스캐폴딩 간 편차 4% 이내" 주장)로 오픈 MoE 플래그십 경쟁에 참전하고, 같은 날 **[[TencentDB-Agent-Memory]]**(완전 로컬 에이전트 장기 메모리, MIT·TypeScript)로 [[에이전트-메모리-레이어]]의 실물 구현체를 냄. 실행 런타임([[CubeSandbox]])·보안([[Multi-Layer-Agent-Red-Teaming]])에 이어 **모델·메모리**까지 = 에이전트 인프라 전방위 커버.

## 관련 페이지
- [[teamai-cli]] — 팀 단위 에이전트 하네스 동기화 CLI (2026-09-10)
- [[Hy3]] — Hunyuan 295B/21B MoE 오픈 모델 (2026-07-09)
- [[TencentDB-Agent-Memory]] — 완전 로컬 에이전트 장기 메모리 (2026-07-09)
- [[CubeSandbox]] — 에이전트 코드 격리 실행 샌드박스
- [[Multi-Layer-Agent-Red-Teaming]] — 다층 에이전트 레드팀(AI-Infra-Guard)
- [[Distribution-wise-Rewards]] — Hunyuan 분포 보상 시각생성
- [[HY-Embodied]]
- [[HY-World-2.0]]
- [[AI-에이전트-프레임워크]]

## 원본
- 대표 레포: https://github.com/TencentCloud/CubeSandbox
- 신뢰도: ⭐⭐⭐⭐ (빅테크·다수 오픈 릴리스)

---

## 🔄 2026-09-12 — [[WeKnora]] ⭐22,480, 그리고 **라이선스 관행이 벤더 규칙이 됐다**

> [!insight] [[WeKnora]] — 문서를 RAG·에이전트·**자가유지 위키** 3출구로
> ⭐**22,480** · fork **3,231** · **Go** · created 2025-07-22 · 당일 푸시 · 이슈 746(2026-09-12 API 실호출).
> **Wiki Mode 가 핵심이다** — *"agents distill raw documents into a **self-maintaining, interlinked markdown knowledge base** with an interactive knowledge graph, complete with manual editing, **revision history and one-click rollback**."*
> v0.5.0 GA → v0.5.2 **4만 문서 확장** → v0.7.2 **행 단위 diff + 롤백**.
> → 🎯 **[[LLM-Wiki]] 패턴이 개인 도구에서 기업 인프라로 넘어간 지점**이고, **이 볼트에 없는 리비전·롤백을 갖고 있다.**
> v0.8.0은 에이전트 실행 층을 두껍게 했다 — 세션 지속 **Docker / E2B / Cube 스킬 샌드박스**(Local 호스트 프로세스 백엔드는 **제거**), 테넌트 스킬 카탈로그, **교차세션 장기기억**(profile/preference/fact/task/interest + `search_memory`) → [[에이전트-메모리-레이어]].
> 💡 **v0.3.0에 Korean i18n** 이 이미 들어와 있다.

> [!warning] 🔴 벤더 규칙 승격 — Tencent 레포의 `NOASSERTION` 은 형식의 부작용이다
> **3일간 같은 일이 두 번 났다**: 09-10 [[teamai-cli]] · 09-12 [[WeKnora]] — **둘 다 API `spdx_id: NOASSERTION` 인데 실제로는 MIT.**
> 원인이 구조적이다: Tencent는 **서드파티 고지를 LICENSE 파일에 합친다.** WeKnora LICENSE는 **158,420B**이고 MIT 선언은 **8행**에 있다(볼트 실측). 파서가 표준 MIT 텍스트로 인식하지 못한다.
> → 🎯 **규칙: Tencent 레포의 `NOASSERTION` 은 제약 신호로 읽지 말고, LICENSE 본문 앞부분(8행 근처)을 먼저 확인한다.** → [[파생표기-함정]]
> ⚠️ 단 **서드파티 컴포넌트는 별도 라이선스**(Apache-2.0 등) — 부분 재사용 시 `THIRD_PARTY_NOTICES.md`·`licenses/` 확인 필요.

## 관련 페이지 (2026-09-12 추가)
- [[WeKnora]]
- [[LLM-Wiki]]
- [[teamai-cli]]
- [[파생표기-함정]]
- [[에이전트-메모리-레이어]]

## 🔄 2026-10-24 추가 — HF 10-23 목록 2건
- [[WeVisOne-VL]] (WeChat Vision · 2B/4B · ★93): GitHub API `NOASSERTION` 인데 LICENSE 본문은 **Apache-2.0** — 위 벤더 규칙(서드파티 고지 병합 → 파서 실패)의 **3번째 재현**. 레포에 실코드·가중치 실존.
- [[FAPL]] (Tencent Video 7인 참여): HF `organization`=tencent 이지만 **1저자·교신은 MMLab@HKUST** — 단일 org 필드가 주도 기관을 숨긴다 → [[복합지표-분해]]. 코드 레포는 README 만 → [[선언된-구현체-공백]].
- [[IQuest-Q1]] 비교표에 [[Hy3]] 등장: Terminal-Bench 2.1 71.7 → 3.0 **3.0**(IQuest 자체측정 *).

## 🔄 2026-10-28 추가
- [[Hy-Nomas]] (Tencent Hunyuan · 8B 인터랙티브 월드모델 · ★328): GitHub API `NOASSERTION`, LICENSE 본문은 **Apache-2.0**(일부 서드파티는 Hunyuan Community License). 위 병합 고지 → 파서 실패 패턴이 다시 나타났다(10-24 기록의 3번째 재현 이후 추가 사례). 공간 기억에서는 Genie 3에 진다.

## 🔄 2026-10-31
- [[Youtu-Parsing-Omni]] — Youtu 팀 5B 전 모달 파서 · 오픈웨이트 공개 · OmniDocBench +0.05 · 처리량 저하 자백.

## 🔄 2026-11-12
- 🆕 [[Qwen3.8-27B-DSpine-b16]] — [[Qwen3.8-27B]] 용 5층 병렬 드래프트(arXiv 2609.36173) · Apache-2.0 · 수락 길이 GSM8K 7.20 vs DFlash2 5.69. 🔴 블록 16 vs 8 비교([[비매칭-비교]]) · 에이전트 벤치 일부는 Tencent 자체 WorkBuddy Bench.

## 🔄 2026-11-16
- 🆕 [[LoopForge]] — 코딩 에이전트 CLI 10종을 역할 · SOP · human gate 로 묶는 셀프호스팅 워크스페이스(Go · MIT+서드파티) · ★1,056 → **2,028(하루 +972)**. README 가 Docker 소켓 · 전체 데이터 열람 · `0.0.0.0` 바인드를 스스로 한계로 명시 · 효과 측정 0. 자사 CodeBuddy 가 요구사항 명확화 · eval 에 고정.

## 🔄 2026-11-22
- 🆕 [[WeVisForensics]] — AI 생성 영상 탐지 에이전트 · 평균 95.2%(+9.0%) · 벤치별 내역 미확인.
- 🆕 [[WeMM-Video]] — 옴니모달 영상 이해 2B~35B-A3B · 120+ 벤치 주장인데 초록 점수 0 · Gemini-3.0-Flash 에는 "격차를 좁혔다".
- 🆕 [[Hy4-flash-GGUF]] — Hy4 flash(220B · 활성 약 12B) GGUF 는 128GB 급. 📌 **Tencent Hy License 1.0 에는 지역 제외 조항이 없다**(볼트 LICENSE 245행 grep 0건) — 이전 Hunyuan 계열과 다른 점. 상업 조항은 연매출 US$50M · MAU 1억 초과 MaaS.

## 🔄 2026-12-03
- 🆕 **[[DiffusionPOND]]** (arXiv 2612.03900 · 업보트 42) — **Tencent Games Central Tech** 소속. few-step 확산 생성기 온라인 RL(교사·보상 그래디언트·우도 불필요) · Wan2.1-1.3B VBench 84.25 · GPU 764시간(경쟁법 3.5배 절감) · MiniMax-H3 33B 오디오+비디오까지 확장. 코드 ★16 · Python 2.47MB · Apache-2.0(논문 당일 생성). 게임 사업부가 생성 모델 튜닝 경로를 공개한 사례.

## 🔄 2026-12-07
- 🆕 **[[CodeV]]** (arXiv 2612.07890 · 업보트 31 · 12-04 게재) — 계층형 에이전트가 3D 코드로 동작·카메라 대역을 만들고 전용 렌더러가 실사화하는 제어형 영상 생성. 자체 CodeVid-Bench 종합 0.791 > Seedance 2.5 0.778 — 단 신체 무결성·시각 품질은 열세, 비교 기준이 자작 벤치([[한정어-탈락]] 경미 유죄 판정). 코드 공개(robingg1/CodeV) — 가중치 공개 여부 미확인([[선언된-구현체-공백]] 신유형).

## 🔄 2026-12-16
- 🆕 **[[JiT-World]]** (arXiv 2612.22951 · 업보트 51 · Tencent ARC) — 코딩 에이전트가 3D 박스·NPC 행동 프로그램을 **필요할 때 생성**하고, 월드 엔진이 카메라 기준 2D로 투영, 스트리밍 영상 모델이 "2D 박스 + 카메라 자세로 검색한 과거 클립"을 조건으로 다음 클립 생성. 3D 주석·재구성 없이 일반 영상 추적으로 학습하는 기하 경량화. 🔴 초록 정량 수치 0건 — 코드(TencentARC/JiT-World) 실재성은 후속 배치 검증. [[CodeV]](12-07 · 3D 코드 → 영상)와 조상 관계 여부 미대조 — 같은 사업부 계열 가능성, [[동일대상-분리오판]] 아닌 계보 질문으로 기록.
