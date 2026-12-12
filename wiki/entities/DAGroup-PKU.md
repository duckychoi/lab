---
title: DAGroup-PKU
type: entity
domain: video-saas
tags: [entity, research-group, pku, image-generation, video-generation]
created: 2026-11-14
updated: 2026-12-12
sources: [G-STAR.md, PhysLoop.md, PyRUA-Coder.md]
reliability: medium
---

# DAGroup-PKU

> [!insight] 한 줄
> GitHub 조직 `DAGroup-PKU`. 2026-11-13 HF 데일리 페이퍼 상위 10편 중 **2편**([[PhysLoop]] 3위 · [[G-STAR]] 4위)이 이 조직 레포를 코드로 걸었고, 두 논문의 마지막 저자가 모두 **Daquan Zhou** 다(HF papers API 저자 목록 볼트 확인).

## 소스
- [[G-STAR]](arXiv 2611.13004 · 42 up · 코드 ★25) — 그룹 크기를 압축률 제곱으로 키워 32×/64× 압축 이산 AR 이미지 생성 · 1024px 2.5초(H200) · 기존 이산 AR 대비 20×.
- 🆕 [[Criteria-Exposure]](arXiv 2611.08318 · 21 up · 코드 없음 · 2026-11-16 수록) — 체화 자기개선 코딩 에이전트가 벤치 성공 판정 기준을 보면 과제가 아니라 검증기에 과적합한다는 통제 실험. 마지막 저자 **Daquan Zhou**(3편째 동일) · HF papers API `organization` = DAGroup-PKU.
- [[PhysLoop]](arXiv 2611.16748 · 44 up · 코드 ★34) — LLM 물리 지식을 하네스로 묶어 영상 생성 모델의 학습 영상 구축 · 국소 수리 · 영상 10만 개 공개.

## 관찰
- 두 논문 모두 **생성 모델의 효율/데이터** 쪽이고, 초록에 벤치 점수를 적지 않는다(G-STAR "competitive" · PhysLoop 수치 0) — 헤드라인은 속도(20×) · 규모(10만)다.
- 🔴 조직명의 "PKU"가 북경대 소속을 뜻하는지, 저자 소속이 무엇인지는 볼트 미확인(HF API `organization` 필드는 조회하지 않았다 — [[복합지표-분해]]의 경고대로 그 필드만으로 소속을 단정하지 않는다).

## 🔄 2026-11-16
- 3번째 논문 [[Criteria-Exposure]] 는 앞 2편(생성 효율 · 데이터)과 달리 **평가 타당성** 논문이고, 역시 초록 정량 수치 0건 — 이 그룹 초록 3편 연속 "수치 없음". 🔴 소속("PKU") 미확인은 그대로(조직 필드는 HF 조직명일 뿐).

## 🔄 2026-12-12
- 4번째 논문 🆕 **[[PyRUA-Coder]]**(arXiv 2612.17172 · 업보트 51 · 12-11 페이지 4위 · 게재 2026-12-10 — 볼트 arXiv XML 실측 일치) — [[PyRUA-Lean]](2610.01939 · 10-02 수록)에 이어 **PyRUA 계열 2번째 소스**. 로봇 사용 에이전트(행동을 코드로 · 토큰 18–45배 절감 · RoboTwin 2.0 57.1%) — 앞 3편(영상 생성 효율 · 데이터 · 평가)과 달리 **도메인이 로봇으로 이동**(볼트 분류 slam-3dgs · [[임바디드-AI]]). 볼트 엔티티 page domain은 video-saas 유지, 본 소스만 slam-3dgs.
- 🔴 **HF API에 연결 레포 없음** — 가중치 · 코드 공개 여부 ⬜ 미확인(이 그룹 논문 중 처음). PyRUA-Lean과의 관계(같은 그룹 후속인지)도 ⬜ 미확인 — "PyRUA" 접두어 · RoboTwin 2.0 벤치 공통만 확인.
- 🎯 **초록 4편 연속 "수치 없음" 기록은 여기서 깨졌다** — PyRUA-Coder는 초록에 수치 4종(토큰 18–45배 · 턴당 약 1초 · +6.6/+12.1%p · 57.1%)을 명시.

## 관련 페이지
- [[Criteria-Exposure]] · [[G-STAR]] · [[PhysLoop]] · [[PyRUA-Coder]] · [[PyRUA-Lean]] · [[AI-영상-생성-2026]] · [[video-saas]] · [[임바디드-AI]]
