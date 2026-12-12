---
title: Meta — 에이전트 지향 오픈 디자인 시스템 배포 빅테크
type: entity
domain: ai-news
tags: [ai-news, entity, meta, facebook, design-system, speech, multilingual, big-tech]
created: 2026-07-09
updated: 2026-12-12
sources: [astryx.md, mms-300m.md, universal-brain-base.md]
reliability: high
---

> [!insight] 2026-09-18 추가 — [[mms-300m]]: **1,400+ 언어 음성 백본. 그리고 3년 3개월 방치됐다**
> DL(30일) **22,002** · ♥565 · **cc-by-nc-4.0 = 비상업 전용** · 약 **50만 시간** 사전학습 · 3억 파라미터
> 🔴🔴 **볼트 실측이 카드 주장을 구조적으로 확증한다**: **`pipeline_tag: None`** — **HF가 이 모델에 과제를 배정하지 못한다.** 카드의 *"This model **should be fine-tuned**"* 는 겸손이 아니라 **플랫폼 메타데이터와 일치하는 사실**이다 → [[메타데이터-부재-추론]] 정상 사례
> 🔴 **`lastModified: 2023-06-05`** — 카드의 `How to finetune` 섹션이 *"Coming soon..."* 인 채로 **3년 3개월**이다. **누락이 아니라 포기된 문서.**
> 🎯 **그래서 오늘 트렌딩에 오른 원인은 전적으로 수요 측이다**(공급 측 변화 0). 볼트가 원인을 절반 좁혔고 나머지는 미확인.
> 📌 09-15의 *"상시 인프라 바닥"* 4번째 항목 — [[huggingface-transformers]]·[[clip-vit-base-patch32]]·[[distilbert-base-uncased]] 에 이어 → [[암묵을-명시로]]
> 🎯 **이 회사의 볼트 내 자리**: [[astryx]](디자인 시스템) + 이번(다국어 음성 백본) = **둘 다 "남이 그 위에 만들라고 내놓은 것"**. Meta는 완성품이 아니라 **바닥을 배포한다.** 🔴 단 이번 건은 **비상업 라이선스**라 그 바닥에 상업적 제약이 걸린다.


# Meta (메타 / facebook)

> [!insight] 핵심 인사이트
> Llama·React·PyTorch로 오픈 생태계에 깊게 관여해 온 빅테크. 위키 맥락의 신규 신호는 **[[astryx]]**(facebook/astryx, ⭐7,301·MIT·React+StyleX) — "**사람과 에이전트가 함께 만드는 방식**"을 전제로 설계한 오픈 디자인 시스템. 컴포넌트 내부를 투명하게 열고(open internals) 스타일 락인을 없애 **에이전트가 UI를 읽고 생성·수정하기 쉽게** 만든 것이 핵심. [[Google-Labs]]의 design.md(에이전트용 디자인 명세)와 함께 "**디자인 시스템 자체를 에이전트가 소비**"하는 빅테크 흐름을 대표.

## 도메인별 추출 (ai-news)

- **신뢰도**: ⭐⭐⭐⭐ — 대형 빅테크, React/StyleX 원 제작사라 디자인 시스템 신뢰성 높음. (astryx는 Beta)
- **즉시 활용**: 낮음(스택 종속) — React+StyleX 환경에서 에이전트 UI 생성 실험 시 후보.
- **6개월 영향력**: "디자인 시스템 = 사람용 문서"에서 **에이전트 소비형 구조**로 전환하는 흐름을 빅테크가 선도. UI 생성 에이전트의 품질이 디자인 시스템 설계에 좌우됨.

## 관련 페이지
- [[astryx]] — 에이전트 지향 오픈 디자인 시스템 (대표 산출물)
- [[Google-Labs]] — 에이전트용 디자인 명세(design.md) 유사 흐름
- [[바이브코딩]] — AI UI 생성 패러다임
- [[ai-news]]

## 원본
- 대표 산출물: [[astryx]] (GitHub facebook/astryx, ⭐7,301, MIT)
- 신뢰도: ⭐⭐⭐⭐ (빅테크·React/StyleX 원 제작사)

## 🔄 2026-11-12
- [[astryx]] — 레포 경로 `facebook/astryx` → **`meta/astryx`**(301 · 레포 ID 1131202426 동일). ★7,301(07-09) → **★25,696**, 당일 트렌딩 1위(+2,776). README "Meta 내 13,000+ 앱 사용"은 자체 주장. 조직 경로가 바뀌면 URL 기반 중복 검사가 실패한다 → [[정규명-우선-중복검사]].

## 🔄 2026-11-14
- 🆕 [[dinov3-vitl16]] — DINOv3 ViT-L/16(7B 증류 · 3.03억 파라미터 · 누적 dl 8,824,385 · 수동 승인 게이트). 2025-08 모델의 재트렌딩. LICENSE "worldwide" — 지역 제외 조항 없음([[라이선스-지역-제외]] 음성 대조군).

## 2026-11-19 갱신
- [[Meta-Llama-3-8B-Instruct]] — 2024-04 기준선 모델이 trendingScore 50.5 로 재부상(30일 dl 42.3만 · 누적 4,922만 · gated). 원인 미확인. 후속 [[Llama-3.1-8B-Instruct]] 대비 30일 dl 약 1/13.

## 🔄 2026-12-12
- 🆕 **[[universal-brain-base]]** (facebook org 명의 게시 확인 · dl30 **19,657** · ♥316 · CC-BY-NC-4.0 **비상업** · 비게이트 · created 2026-12-02 · params 130,386,368 — 볼트 HF API 실측, 수집기와 **전부 정확 일치**) — EEG·MEG·iEEG·fMRI·fNIRS **다섯 종 뇌 기록** 11.3만 시간을 한 마스크드 오토인코더에(뇌 토큰 75% 마스킹 + 자극 특징 예측). **인코더 전용 배포**(디코더 미포함) — [[mms-300m]]과 같은 **"남이 그 위에 만들라고 내놓은 바닥 + 비상업 라이선스"** 패턴의 뇌 버전. 🏆 카드의 벤치 서술은 **large 버전 기준이고 base 점수가 아니며 수치도 없다** — 버전 한정을 카드가 직접 명시한 [[자기제한-명시]]/[[한정어-탈락]] 양면 사례. Meta의 볼트 축: 디자인([[astryx]]) → 음성([[mms-300m]]) → **뇌**.
