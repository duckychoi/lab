---
title: Recurloop Transformer — 층 반복(깊이 루프)과 토큰 간 상태 전달(가로 루프)의 결합
type: source
domain: local-llm
tags: [local-llm, slm, looped-transformer, parameter-efficiency, self-limiting, flops-vs-clock]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/papers/2612.03907]
reliability: medium
---

# Recurloop Transformer — arXiv 2612.03907

**URL**: https://huggingface.co/papers/2612.03907 (볼트 arXiv XML 확인 — *"Recurloop Transformer: Superposition Across Depth and Tokens"* · 12-02)
**지표**: 업보트 44(12-04 페이지 3위) · 소속 **ZGCAGI** · 코드 https://github.com/zgcagi/Recurloop(★3 · 모델·데이터·코드 공개 명시) · 게재 2026-12-02 · 113M–1.3B

## 핵심 인사이트
> [!insight] **"동일 FLOP"은 동일 비용이 아니다 — 토큰당 비용이 7배인 우승자**
> 1.3B 학습 처리량 **8.2k tok/s(표준 57.2k)** · 메모리 **67.4 GiB(표준 45.6)** · MFU **42.0%(표준 58.2)**(표 4) — 🏆 **FLOP을 고정하면 벽시계·메모리·MFU가 전부 희생된다.** "동일 토큰·동일 FLOP 기준 Transformer·Looped 모두 이김"(초록 · 최대 2.39× FLOP 효율 · H100 벽시계 1.64–1.85×)과 처리량 1/7이 **동시에 참**인 이유: 질당 리소스 효율과 속도는 다른 축이다 → [[단위-불일치]] / [[배수-조건분산]] 의 모델 학습판. 실용성 판단: **데이터가 한정된 상황의 소형 모델 품질 연구용 — 배포용 체크포인트로는 동급 대비 우위 제한적.**

> [!insight] 🏆 **볼트 판정(2026-12-05) — [[자기제한-명시]] "표현 선택형" 무죄, "생략"과 "과대"의 경계를 처음으로 그은 사례**
> 수집기 판정 요청: 초록이 10과제 평균·수학·코딩 4개 우위만 언급하고 **5개 과제 패배(ARC-C · HellaSwag · WinoGrande · BBH · GSM-Symbolic)와 학습 처리량 1/7은 본문 표로만 공개** — 위반인가? ⚖️ **판정: 위반 아님.** 초록의 서술은 전부 사실이고 비교 범위를 스스로 한정했다(*"10과제 평균 · 수학·코딩 4개"* — [[한정어-탈락]] 회피). 기존 반대 사례 8건(MeT · Sage-Interaction · Beers 등)은 전부 **"초록이 과대 주장"**(comparable · leading · nearly fully)이었으나, 이 건은 **초록이 주장하지 않은 것을 본문 표가 전부 공개**한다. 📌 **새 조항: "초록에 없음"은 그 자체로 위반이 아니다 — 초록이 한 유리한 주장이 근거를 초과할 때만 위반이다.** 단, 초록 채널의 선택성 자체는 반복되는 구조(10-03 매체 단위 규칙 재확인).

## 도메인별 추출 (local-llm)
- **아키텍처**: 공유 층을 토큰 내에서 반복(Looped) + 각 위치의 최종 상태를 다음 토큰으로 전달(가로 루프)을 결합하면 "토큰 정체성 vs 누적 이력" 충돌로 Looped보다 못해진다는 문제 제기 → 해결: **게이트형 RMS 재스케일 피드백 · 비대칭 2스트림 · 주기적 다중 패스**.
- **수치 대차**: Recurloop-1.3B(130B 토큰) 10과제 평균 **55.65** > Qwen3.5-2B-Base **53.60**. 🔴 같은 루프 계열 **Ouro-1.4B(7.7T 토큰)는 66.65** — 데이터 규모가 다른 비교는 우위 주장에 안 섞인다. 엔티티 추적 24.1%(Transformer 4.9) · CRUXEval-O 34.8%. 추론 2패스 Parallel KV는 단일 패스 속도의 87–93%(표 5).
- **Hermes/ChinameBot 적용**: 현 시점 NO — 배포 체크포인트 부적격(위 판정). 다만 **"고정 파라미터에서 품질 끌어올리기"는 온디바이스 SLM 연구 방향**으로 추적 가치.

## 관련 페이지
- [[zgcagi]] — 소속 조직
- [[자기제한-명시]] — "생략형 무죄" 첫 판정례
- [[단위-불일치]] · [[배수-조건분산]] — FLOP 고정 vs 벽시계/메모리
- [[Ouro]] — 🟡 볼트 보유 여부 확인 필요(루프 계열 비교 대상)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/papers/2612.03907
- 검증: arXiv XML 제목·게재일 실측(2026-12-05 일치) · 본문 표 1–5 수치는 수집기 HTML 판독 인용 · 코드 레포 존재 확인(★3)
- 신뢰도: ⭐⭐ (모델·데이터·코드 공개 명시 · ★3 소규모 · 볼트 본문 직접 판독 미실시)
