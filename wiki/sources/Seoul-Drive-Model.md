---
title: "Seoul Drive Model — 서울 공공데이터(차선 지도·신호·교통량)를 자연어로 조종하는 주행 월드모델: Claude Opus가 프로그램 작성, Gemma-4-31B가 주행, Cosmos3-Nano가 렌더 (NAVER AI Lab, arXiv 2612.11222)"
type: source
domain: slam-3dgs
tags: [slam-3dgs, ai-news, world-model, driving-simulation, video-generation, naver, seoul, benchmark, arxiv, self-limiting]
created: 2026-12-08
updated: 2026-12-08
sources: [https://huggingface.co/papers/2612.11222]
reliability: medium
---

# Seoul Drive Model — arXiv 2612.11222

**URL**: https://huggingface.co/papers/2612.11222
**지표**: HF 데일리(12-08) 2위(업보트 84) · arXiv 원제 *"Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds"* · 게재 2026-12-07 · [[NAVER]] AI Lab · 코드 github.com/naver-ai/seoul-drive-model(★10)

## 핵심 인사이트
> [!insight] **"프로그래머블 주행 월드"의 입력이 픽셀이 아니라 서울 공공데이터 + 자연어 질문 — 3단 에이전트 분업(프로그램·주행·렌더)**
> 서울의 **차선 단위 도로지도 · 신호 데이터 · 교통량 공공데이터**로 교통 시뮬레이션을 만들고 영상 생성기와 결합한 [[월드모델]]. 자연어 가정 질문("구급차 접근 시 차량들이 어떻게 비키나")을 **LLM 서버 에이전트(Claude Opus)**가 실행 가능한 프로그램으로 바꾸고 **결과를 보고·수정**하는 루프, 주변 차량은 **클라이언트 에이전트(Gemma-4-31B)**가 운전, 생성기(**Cosmos3-Nano 초기화 · H100 16장 · 2만 스텝**)가 **임의 차량 시점 영상**으로 렌더링하며 **Consensus Cache**가 시점 간 외형 일관성을 유지. **수치(표 3 · Seoul-Request-Bench 통과율, 수집기 판독 인용)**: 요청 이벤트 발생 **0.781** · 인과 일관성 **0.762** · 물리 타당성 **0.633** vs 최고 베이스라인 Cosmos3-Nano 0.529 · 0.594 · 0.383 — 인과 일관성에서 격차가 가장 큼. **캐시 제거 시 FID 23.68 → 31.10** — Consensus Cache가 외형 일관성의 실체. [[carla]]류 시뮬레이터(엔진이 세계를 계산)와 생성형 월드모델(모델이 세계를 그림) 사이에서 **"시뮬레이션이 로직, 확산이 렌더"로 갈라놓은** 사례 — [[Vidu-S3]]의 S3-Game("엔진 저품질 RGB → 스타일 렌더")과 같은 분업 구조.

> [!warning] 자체 벤치가 측정기 — LLM이 질문을 만들고 VLM이 채점한다
> Seoul-Request-Bench는 **자체 벤치**이고 **LLM이 만든 질문을 VLM이 채점** — 채점자와 피평가자가 같은 계열 생성물로 묶인 구조([[측정도구-먼저-반증]] 축: 채점기가 거짓을 거짓으로 읽지 않음의 증명이 먼저). 벤치 점수가 외부 기준선과 교차검증되기 전까지는 "통과율 0.781"의 의미가 벤치 정의 안에 갇혀 있다. nuScenes 박스 정렬은 **"경쟁력 있는" 수준(최고 아님)** — 지는 칸이 표에 남아 있다.

## 도메인별 추출 (slam-3dgs)
- **현재 SOTA**: 자체 벤치 Seoul-Request-Bench 기준 베이스라인 대비 3항목 선도(표 3 위 인용) — 단 자체 채점. 외부 벤치(nuScenes 박스 정렬)는 "경쟁력 있는" 수준으로 SOTA 주장 아님. 감지 오류는 3D 박스 검출 의존.
- **실시간 가능성**: 실시간 주장·지연 수치는 raw 수집 범위에 없음 — **미확인**. 확인된 것은 학습·렌더 비용(H100 16장 · 2만 스텝)으로 오프라인 파이프라인 성격.
- **카메라 파이프라인**: 입력은 지도·신호·교통량 **비시각 공공데이터**(+ 시뮬레이션 상태), 출력은 **임의 차량 시점 영상** — 카메라가 시점 파라미터가 되는 구조. 시점 간 외형 일관성은 Consensus Cache(제거 시 FID 23.68→31.10).
- **응용 가능성**: 자연어 가정 질문 → 실행 프로그램이므로 **시나리오 테스트 · 주행 데이터 생성 · 교통 상황 리허설**이 바로 후보. 차선 지도·신호 데이터를 가진 도시라면 서울 외 재사용 문제는 데이터 정합성([[자기제한-명시]] 명시 범위). 볼트 축으로는 [[carla]](엔진 기반 시뮬레이터)와 [[WBench-Long]](월드모델 장시간 평가) 사이를 잇는 지점.
- **필수 레퍼런스**: github.com/naver-ai/seoul-drive-model(★10) · arXiv 2612.11222 — 재현 확인 시 서버 에이전트(Claude Opus)의 프로그램 생성·수정 루프 프롬프트가 핵심 관찰 대상.

## 관련 페이지
- [[월드모델]] — 소속 축(교통 시뮬레이션 + 영상 생성 결합)
- [[carla]] — 엔진 기반 주행 시뮬레이터(대비 축: 로직-렌더 분업)
- [[WBench-Long]] — 월드모델 장시간 평가 벤치(자체 벤치 구조 공유)
- [[NAVER]] — 제작 조직(NAVER AI Lab)
- [[Anthropic]] — 서버 에이전트 LLM(Claude Opus) 공급자
- [[자기제한-명시]] — 한계 절(데이터 의존성·3D 박스 검출 오류 명시 · 긍정 후보)
- [[측정도구-먼저-반증]] — LLM 출제→VLM 채점 자체 벤치의 채점기 검증 축
- [[slam-3dgs]]

## 원본
- 출처: https://huggingface.co/papers/2612.11222
- 검증: 볼트 arXiv XML 실측 2026-12-08 — 제목·게재일(2026-12-07) 수집기 일치 확인. 표 3 통과율 · FID 수치는 **수집기 판독 인용** · 본문 직접 판독 미실시
- 신뢰도: ⭐⭐ (자체 벤치 자체 채점 — LLM 출제·VLM 채점 구조 · ★10 초기 단계 · nuScenes 정렬은 최고 아님)
- 한계: Seoul-Request-Bench 점수는 벤치 정의 밖에서 재해석 불가 — 인용 시 "수집기 인용" 병기. 실시간성·서울 외 도시 일반화는 미확인
