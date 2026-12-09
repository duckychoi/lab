---
title: RSI 프레이밍 — 두 조직이 같은 달에 "재귀적 자기개선"을 미래형으로 썼다
type: concept
domain: ai-news
tags: [ai-news, concept, rsi, 한정어, 마케팅, 신설]
created: 2026-09-18
updated: 2026-12-09
sources: [SoL-Pi.md, NeoHorse-1-4B.md, NeoHorse-1-9B.md, TokenRhythm.md, NeoHorse-1-Paper.md, ModularRSI.md, RSIAgent.md, Physical-RSI.md, RSI-Exam.md, ZGCM-1.5.md]
reliability: medium
---

# RSI 프레이밍

> [!insight] 한 줄
> **2026-09 에 두 독립 조직이 "재귀적 자기개선(RSI)"을 채택했고, 양쪽 다 달성이 아니라 지향으로 적었다. 저자는 선을 지켰고 — 넘는 것은 요약하는 쪽이다.**


> [!insight] 🆕 2026-09-19 — 모논문 본문이 **"루프 1회"를 저자 서술로 확정**했다 → [[NeoHorse-1-Paper]]
> *"The results also reflect a **single pass** of the evaluation–selection–update loop"* · *"an **initial attempt** at recursive self-improvement **rather than a definitive demonstration**"*.
> 🎯 볼트 캔버스의 "RSI 최소조건 = 루프 2회, 아직 1회"가 **추정에서 저자 확인으로** 올라갔다. **이 논문은 [[자기제한-명시]] 의 모범 사례다** — 제목·초록·결론·한계 절 네 곳이 전부 미래형/한정형.
> 🔴 **정정**: 사례 ②의 "업보트 421 · ★535"는 09-19 실측 **170 · ★599(GitHub)**. 그리고 ★599 레포는 **학습 코드가 없다**(README·PDF·추론 예제 2개) — "코드 공개"로 읽지 말 것.
> ❓ 아래 "둘이 왜 같은 단어를 골랐나"의 ②(한쪽이 다른 쪽을 따랐다)는 **여전히 미확인** — NeoHorse 본문의 RSI 인용은 [11, 31]이고 SoL-Pi 인용 여부는 볼트가 대조하지 않았다.

## 사례 2건, 같은 달, 다른 조직

**① [[SoL-Pi]] — [[NVIDIA]] NVlabs · 2026-09-17 · 업보트 35 · ★2,185**
초록: *"We take an **RSI-inspired** approach at the harness layer"*
🎯 **`-inspired`** 가 한정어다. RSI를 했다고 하지 않고 **RSI에서 착상했다**고 적었다.
✅ 그리고 **주장은 효율 수치로 한정**된다 — 토큰 44.7~49.0% 절감, 정확도는 *"comparable"*(동등). **능력 개선을 주장하지 않는다.**

**② [[TokenRhythm]] — 논문 `arxiv:2609.08183` · 2026-09-08 · 업보트 421 · ★535**
제목: *"**Towards** Recursive Self-Improvement via Agentic Post-Training with Routing Harness"*
모델 카드: *"RSI를 향한 **초기 프로토타입**"* · *"extending this loop across successive iterations is the **next step**"*
🎯 **`Towards` · `초기 프로토타입` · `next step` — 세 곳 모두 미래형이다.**

## 🎯 공통 구조 — RSI는 결과가 아니라 **동기 서술**로 쓰인다

두 사례 모두 같은 자리에 RSI를 놓는다: **"왜 이 일을 하는가"** 의 답이고, **"무엇을 달성했는가"** 의 답이 아니다.
실제 달성분은 둘 다 **측정 가능한 좁은 것**이다 — 토큰 절감률(SoL-Pi) · 10벤치 평균 +5.93(NeoHorse).

📌 **볼트 판정: 이건 과장이 아니다.** [[자기제한-명시]] 의 기준으로 보면 **양쪽 다 합격**이다 — 자기 주장의 상한을 스스로 적었다.
🔴 **위험은 전달 단계에 있다.** *"RSI를 구현한 모델"* 로 한 단계만 옮기면 저자가 쓰지 않은 주장이 된다 → [[한정어-탈락]]

## 🔴 그런데 왜 둘이 같은 단어를 골랐는가 — 볼트가 모르는 것

같은 달, 다른 조직(NVIDIA vs 미상), 같은 프레이밍, **둘 다 하네스 층**.
🎯 **가능한 설명 셋, 구분 불가**: ① 분야 어휘가 실제로 이동했다 ② 한쪽이 다른 쪽을 따랐다(NeoHorse 논문이 9일 먼저다) ③ 자금·주목 환경이 이 단어를 보상한다.
🔴 **볼트는 SoL-Pi 본문을 읽지 않았고 인용 관계를 확인하지 않았다.** 🎯 **NeoHorse 논문이 업보트 421인데 볼트에 없다**([[선발창-누락]]) — **그것을 읽으면 ②를 확인할 수 있다.**

## 볼트 규율 — 이 단어를 만났을 때

1. **시제를 먼저 본다** — `towards` · `-inspired` · `next step` · `초기` 는 **전부 미래형 표지**다
2. **측정된 것만 옮긴다** — RSI는 동기, 숫자는 결과. **둘을 같은 문장에 넣지 않는다**
3. 🔴 **"루프가 반복됐다"는 증거를 요구한다** — RSI의 최소 조건은 **2회 이상의 반복**이고, 두 사례 모두 *"다음 단계"* 라고 적었다 = **아직 1회다**
4. ✅ **한정어를 지운 요약을 발견하면 원문 시제로 되돌린다**

> [!question] 미해결
> **RSI 주장의 최소 검증 기준이 무엇인가.** 🔴 볼트에 기준이 없다. *"루프 2회 이상 + 각 회차 성능 기록"* 이 후보이지만 **어느 논문도 그 형태로 보고하지 않는다.**
> 그리고 **이 어휘가 몇 건까지 늘어나는지 세어야 한다** — 2건은 우연일 수 있다. 📌 **다음 배치부터 `RSI`·`self-improving`·`recursive` 를 카운트한다.**


> [!insight] 🆕 2026-09-19 — **7일간 "RSI" 명칭 논문 5건, 개선 대상이 4종으로 갈렸다**
> 가중치([[NeoHorse-1-Paper]], 루프 1회) · **하네스 코드**([[ModularRSI]], 3 에폭×5모듈+통합 = 16 에폭·generation 14) · 탐색 정책([[Dream-RSI]]) · **메모리 파일**([[RSIAgent]], 학습 없음).
> 🎯 **[[ModularRSI]] 가 "루프 2회+ · 세대별 기록" 최소조건을 형식상 처음 충족**했다 — 단 대상은 가중치가 아니라 하네스 코드.
> 🎯 같은 날 두 논문이 일반화에 **정반대 프로토콜**: ModularRSI 는 벤치와 분리된 2,000과제로만 진화 / RSIAgent 는 목표 과제 자체를 연습.
> 📌 위 "둘이 왜 같은 단어를 골랐나"의 설명 ①(분야 어휘 이동) 쪽으로 기운다 — 4개 논문 모두 NeoHorse(2609.08183)를 인용하지 않는다(서브 조사 확인).

## 관련 페이지
- [[ModularRSI]]
- [[RSIAgent]]
- [[NeoHorse-1-Paper]]
- [[SoL-Pi]]
- [[TokenRhythm]]
- [[NeoHorse-1-4B]]
- [[NeoHorse-1-9B]]
- [[하네스-설계-축]]
- [[선발창-누락]]
- [[한정어-탈락]]
- [[자기제한-명시]]
- [[NVIDIA]]
- [[Dream-RSI]]
- [[AutoResearchClaw]]

---

> [!insight] 2026-09-29 — **같은 배치에서 RSI 수사의 농도 차이 2단계가 관측됐다**
> | | [[TraceDance]] | [[HexaAnything]] |
> |---|---|---|
> | 분량 | **마지막 한 문장** | **초록의 약 1/4** |
> | 표현 | *"**could** serve as a key component of the RSI loop"* | *"enabling evolution from tools and Harness to **model weights, architectures, and ultimately hardware and task design**"* |
> | 뒷받침 | 본문 전체가 정량치(252,557 / 107 / 26.7%) | 🔴 **성능 수치 0개** |
> | 관측 vs 전망 | 전망임이 조동사로 명시 | *"We observe data, model, and tool self-evolution"* 한 줄이 관측, 나머지는 future work |
> 🎯 **판별 규칙이 하나 생긴다: RSI 문구의 길이와 본문 정량성이 반비례하는 경향.** 수치가 있는 논문은 RSI 를 한 줄로 끝내고, 수치가 없는 논문은 RSI 로 문단을 채운다.
> 🔴 **단정하지 않는다** — 표본 2건이다. 다음 배치부터 **RSI 문구 길이 ↔ 초록 내 수치 개수**를 같이 기록해 표본을 쌓는다.

## 🔄 2026-10-25 — 표본 3: **RSI 를 제목에 단 서베이가 RSI 부재를 결론으로 적었다**
- [[Physical-RSI]](NUS · 57 up): *"the physical studies reviewed here **have yet to isolate gains attributable to recursion**"* · 초록 전체가 RSI · **수치 0개** · 코드 = Awesome 리딩리스트
- 09-19 판별 규칙(*RSI 문구 길이 ↔ 수치 개수 반비례*)과 **형식상 부합**. 🔴 **그러나 이것은 과장이 아니다** — 서베이는 원래 수치가 없고, RSI 를 미래형 동기가 아니라 **미입증 상태**로 서술한다.
- ⇒ 🆕 **규칙 보정**: 반비례 규칙은 **실험 논문에만** 적용한다. 서베이·포지션 페이퍼는 제외하고, 대신 *"RSI 를 관측으로 쓰는가, 미입증으로 쓰는가"* 를 본다.
- 부록: 같은 배치 [[RecursiveSI]] — 조직명에 RSI 어휘, 카드 본문엔 RSI 주장 0 · 수치 3개(이름만 차용).

## 🔄 2026-10-26 — [[RSIHub]]: 동일 조건 비교가 처음 나왔다 (n=4 같은 방향)
- AHE·Hyperagents·A-Evolve·GEPA 를 **공통 인프라에서 재구현**(ByteDance · 27 up · 코드 ★196). 최대 +13.5%p 는 **4×4 셀 중 1개**(MiniSWE·TB2) · 강한 시드(Codex)에선 TB2 최대 +2.2%p · A-Evolve 는 TB2 공동 1위인데 Banking·MiniSWE 전 split **+0.0** · sealed split **−2.1~−4.1%p 퇴행** · 1회 시행(저자 명시).
- 🎯 볼트 RSI 계열 4건([[ModularRSI]] · [[RSIAgent]] · [[Physical-RSI]] · [[RSIHub]])이 **전부 '보고된 이득 ≠ 일반적 우위'** 방향. ⇒ 규칙 강화: 진화/RSI 기법 이득은 **시드 강도·벤치·sealed split** 3축을 확인하기 전 인용하지 않는다.

## 🔄 2026-10-28 — [[The-Trinity]](NUS · 102 up · 코드 없음): 5번째 사례, 같은 방향
- 헤드라인 +34/+26은 **Oracle 라우팅** 값(배포 가능한 self-routing은 +32.2/+23.5) · Train 28개 중 11개가 **에이전트가 직접 만든 벤치** · native 17개만 보면 **64.4→68.8(+4.4)** · 실로봇 2과제는 n=10. 규칙의 3축(시드 강도·벤치·sealed split)을 적용하면 이득이 크게 줄어든다.

## 🔄 2026-11-03 — 표본 2건 추가, 같은 방향
- [[Video-Generation-Agent-Harness]](서베이): "No surveyed system yet revises the procedure that trains and validates the generator" — RSI 부재를 결론으로 적은 두 번째 서베이다.
- [[CoworkOS]]: 자동 후학습 33.19→42.95(+9.76). 기준선은 자기 seed SFT뿐이고, 저자가 "concurrent interventions rather than isolated causal effects"라고 명시했다. JobBench −2.13.
- [[CUA-Master]]: 한계 절에 "합성 데이터 품질 상한 = 어노테이터 모델 능력"이라고 적혀 있다 ⇒ 재귀개선의 일부는 강한 외부 모델의 증류다.

## 🔄 2026-11-14 — [[PhysLoop]]: 영상 생성 쪽 첫 사례, 같은 방향
- *"marks a key milestone **toward** recursive self-improvement (RSI) in video generation models with **limited** human intervention"*(초록). 달성이 아니라 지향 · 사람 개입 0 이 아니라 "제한적". 루프 회차와 개선 폭은 초록에 없다. LLM 영역 밖(영상 생성)에서 RSI 어휘가 쓰인 볼트 첫 기록이다. 수집기 요약도 이 한정을 보존했다(✅).

## 🔄 2026-12-09 — 축의 분화: 측정(RSI-Exam)과 실천(ZGCM-1.5)이 같은 날 도착
- 🆕 **[[RSI-Exam]]** (UNC Chapel Hill 외 · 업보트 39 · 저자 146) — RSI를 **측정 축**으로 정식화: "동작하는 방법을 개선했을 때 그 이득이 **숨은 입력**에서도 유지되는가"를 6분야 80과제(공개 35 · **비공개 45**)로 시험. 척도: 시작점 0 · 참조 해법 60 · 상한 100. 최고 기록 GPT-6.2 Astra + Codex 평균 **48.7** — 참조 해법(60) 밑. **전 시스템이 보이는 입력보다 숨은 입력에서 하락**(Claude 계열 하락 최소라고 보고). 비공개 45과제는 벤치 적응과 실력을 갈라내는 방어 설계([[벤치마크-이미지-봉인]] 계열 교차).
- 🆕 **[[ZGCM-1.5]]** (zgcagi · 업보트 64 · HF 데일리 1위) — **실천 축**: Environment-Task RSI 사후학습(공개 벤치 진단 → 실패를 새 과제·환경으로 전환 → 검증된 성공 궤적 수집). 🔴 수치는 초록 자기 보고 · 벤치 상승의 대가(긴 추론 · 중복 도구 호출 · 미완료)를 스스로 고지([[자기제한-명시]] 긍정).
- 📌 **3축 체계 완성**: 볼트 RSI 관측은 이제 ①감사(10-16 zgcagi Harness-RSI 루브릭 — "보고된 이득의 검증") ②실천(11월 이래 사례들) ③측정(12-09 RSI-Exam — "이득의 일반성 검정")을 갖는다. 10-25 규칙("관층 vs 미입증")의 상위 프레임. 🎯 같은 조직(zgcagi)이 감사→아키텍처(Recurloop)→실천(ZGCM-1.5)을 순차 출하한 것이 이번 주 축 — RSI 문제를 생태계 전체가 "감사 → 도구 → 측정" 순서로 다루기 시작한 좌표.
