---
title: "Lucebox/LuceLoop-26B-Fast-GGUF — Inkling-2-Mini 간결 추론 가중치 튜닝 파생: 사고 토큰 절반 · 벽시계 2.01배 (튜닝 방법 미기재)"
type: source
domain: local-llm
tags: [local-llm, gguf, concise-reasoning, inkling, latency, warning-undisclosed]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/Lucebox/LuceLoop-26B-Fast-GGUF]
reliability: low
---

# LuceLoop-26B-Fast-GGUF — Inkling-2-Mini 튜닝 파생

**URL**: https://huggingface.co/Lucebox/LuceLoop-26B-Fast-GGUF
**지표(볼트 2026-12-01 API 실측)**: dl **29,258**(수집기 11-30 26,483 → +2,775) · ♥ **86**(64 → +22) · Apache-2.0(원본 상속 — 수집기) · base_model `thinkingmachines/Inkling-2-Mini` · 생성 2026-11-23 · **lastModified 2026-11-28T18:32Z — 11-28 개명(Inkling-2-Mini-Fast → LuceLoop 26B Fast · 출처 표기 명확화)과 정확히 일치** · 런타임 `Luce-Org/lucebox` ★ **3,042**(수집기와 정확 일치 · C++ · Apache-2.0 · 04-03 생성)

## 핵심 인사이트
> [!insight] **같은 품질에서 사고 토큰을 반으로 — "간결 추론"을 가중치에 굽는 파생**
> 볼트 보유 [[Inkling-2-Mini-GGUF]] 계열 원본(26.4B 루프 MoE)의 **가중치를 튜닝한 간결 추론 파생**이다(단순 재포장 GGUF가 아님 → 볼트 판정 4 비해당 — [[Inkling-2-Mini-Uncensored-GGUF]] 전례 축 · NariQ "신규 기법" 선례 확장). 원본 DSpark MTP 스펙큘레이터 동봉, llama.cpp · `luce_server`에 **프롬프트 · 템플릿 변경 없이** 투입.
> **카드 표(자기신고 — AMD R9700 1장 · temp 0 · IQ4_NL 대 IQ4_NL)**: MATH-500 31/40 → **33/40**(벽시계 1.98×) · HumanEval 38/40 → **38/40**(2.21× · 사고 토큰 −74%) · MMLU-Pro 40/50 → **43/50**(1.91×) · 합계 **109/130 → 114/130(+3.8%p · 토큰 −50.2% · 2.01×)**. MATH-500 잘림 5/40 → 0/40 · 일반 산문 KL 0.023 nats(Top-1 일치 93.4%).

> [!warning] 🔴 튜닝 방법 · 데이터 미기재 + 표본 슬라이스 (볼트 판정 5 반영 — 필수 표기)
> - **튜닝 방법 · 학습 데이터가 카드에 전부 미기재**(확인 경로: 카드 전문) — "무엇으로 간결해졌는가"를 재현 · 판단할 수 없다
> - 각 벤치가 **앞쪽 40–50문항만**(`0:40` 슬라이스) 총 130문항 — **+3.8%p는 5문항 차이로 잡음 범위 가능**
> - 에이전트 · 툴콜 · 장문 평가 없음 · 16 GB 빌드(전체 IQ4_NL 14.0 GiB)는 정확도 표 없이 "+17% 디코드"만
> - 자기신고 벤치(같은 하드웨어 · temp 0 · 동일 양자화 대조라 비교 설계는 공정) — 독립 재현 0
> - 📌 볼트 판정 5: 수록 시 [!warning] 필수 + "130문항 · 앞쪽 슬라이스 · +3.8%p는 5문항 차" 표기 유지 · 11-28 개명 병기 — 전부 이행

## 도메인별 추출 (local-llm)
- **신뢰도**: ⭐⭐ — dl 2.9만(성장 중) · 자기신고 벤치 · 튜닝 방법 미기재 · 동일 양자화 대조 설계는 공정
- **실용성 판단**: 같은 품질 수준에서 **사고 토큰 절반 · 벽시계 2배**의 드롭인 교체 후보 — **채택 전 자체 과제로 재검증 필수**(표본 슬라이스 문제)
- **메모리/아키텍처**: IQ4_NL 전체 14.0 GiB — 16 GB급 소비자 GPU 타깃 · DSpark MTP 스펙큘레이터 동봉
- **트레이드오프**: 토큰 −50.2% / 정확도 +3.8%(잡음 가능) — "품질 유지, 속도 2배"를 주장하려면 전체 문항 · 자체 과제 검증이 남은 과제
- **오픈소스 구현체**: https://github.com/Luce-Org/lucebox (★3,042 · Apache-2.0 — 이기종 하드웨어 추론 엔진)
- **액션**: llama.cpp에 투입해 볼트 자체 과제 1개(예: 한국어 요약 20문항)로 사고 토큰 · 정확도 대조 — 결과 나오면 카드 표와 대조 기록

## 관련 페이지
- [[Inkling-2-Mini-GGUF]] — 원본 계열 (unsloth판)
- [[Inkling-2-Mini-Uncensored-GGUF]] — 판정 4 전례(파생 수록 축)
- [[Inkling-2-Small]] — 계열 원본 3종 중 하나
- [[원본-파생-역전]] — "재포장 제외 ≠ 튜닝 파생 제외" 판정 확장
- [[Lucebox]] — 소속 (🆕 엔티티 · HF 조직 18모델)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/Lucebox/LuceLoop-26B-Fast-GGUF · https://github.com/Luce-Org/lucebox
- 검증: 볼트 HF models API(2026-12-01) dl 29,258 · ♥86 · lastModified 11-28T18:32Z(개명일 일치) · GitHub API ★3,042(Apache-2.0). 벤치 표 수치 · 튜닝 미기재 확인은 수집기 11-30 판독 인용. 라이선스는 수집기 보고(Apache-2.0 상속) — HF API 직접 확인 불가([[무응답-오귀속]])
- 신뢰도: ⭐⭐ (자기신고 · 튜닝 방법 미기재 · 슬라이스 표본 — 볼트 판정 5 [!warning] 이행)
