---
title: NAVER
type: entity
domain: ai-news
tags: [ai-news, bigtech, naver, korea, video-understanding, research]
created: 2026-07-10
updated: 2026-12-09
sources: [Compositional-Action-Shortcuts.md, Video-Oasis.md, LaLa-World.md, Seoul-World-Model-2.md, Seoul-Drive-Model.md, MetroMesh.md]
reliability: high
---

# NAVER (네이버 / NAVER Cloud)

> [!insight] 핵심 인사이트
> 한국 대표 빅테크로, 이 위키에는 **NAVER Cloud AI 연구**가 "**영상 이해의 신뢰성·강건성**"이라는 뚜렷한 주제로 등장한다. 2026-07-10 배치에서 국내 대학과 협업한 쌍 논문이 동시에 포착됨: ①**[[Compositional-Action-Shortcuts]]**(경희대 공동, RCORE) — 조합 행동 인식이 시간이 아닌 **객체 지름길**에 의존하는 편향을 완화, ②**[[Video-Oasis]]**(세종대 공동) — 기존 영상 벤치의 **55%가 영상을 안 보고도 풀린다**는 것을 실증. 두 논문 모두 공통 저자군(Inwoong Lee·Taeoh Kim·Minho Shim·Dongyoon Wee)을 공유하며, "**영상 이해가 지름길이 아닌 진짜 시각·시간 증거에 근거해야 한다**"는 일관된 문제의식 — 내 [[down-analysis]]·[[claude-video]] 영상 분석 신뢰성 설계에 직접 인용 가치가 높은 연구 기관.

## 관련 소스
- [[Compositional-Action-Shortcuts]] — RCORE, 객체 지름길 완화 (경희대 공동)
- [[Video-Oasis]] — 영상 이해 평가 감사, 55% shortcut (세종대 공동)

## 관련 페이지
- [[down-analysis]] · [[claude-video]] — 영상 이해 스킬(연구 원칙 이식 대상)
- [[Video-MME-Logical]] · [[Beyond-Static-Leaderboards]] — 영상·에이전트 평가 신뢰성 흐름
- [[ai-news]]

## 원본
- 조직: NAVER / NAVER Cloud (한국)
- 대표 산출물: [[Compositional-Action-Shortcuts]], [[Video-Oasis]] (영상 이해 강건성 연구)
- 신뢰도: ⭐⭐⭐⭐ (대형 빅테크 연구 조직, 학계 공동 논문)

## 🔄 2026-10-25
- [[LaLa-World]] — NAVER AI Lab · 행동·시각 변화를 자연어로 기술해 이종 데이터로 JEPA형 잠재 월드모델 공동학습 · 비디오생성(RAEv2) 정합 비교 **동등 성능 · 학습 1/6 · 계획 13.9배** · 같은 날 반대 노선 [[FRED]](KAIST) → [[대립레시피-동시도착]]

## 🔄 2026-12-05
- 🆕 [[Seoul-World-Model-2]] (arXiv 2612.05086 · 업보트 69 · 12-03 게재) — NAVER AI Lab · SWM1 후속. 자연어 질의 → 지리 DB(서울 관광 API · 국토부 건물 GIS · OSM · Copernicus DEM)로 시나리오 범위 + **카메라 경로 계획** → 지상~항공 서울 시뮬레이션 영상. 🏆 표 2에 **SWM1 대비 퇴보 행을 ▼로 직접 명시**([[자기제한-명시]] 긍정) · 백본 교체(Cosmos3-Nano 16B)만으로 항공 FVD 453.3→312.0 — 개선 귀속 문제 공개. 🎯 볼트 사용자(서울) 직결 지오데이터 파이프라인 — 볼트 보유 [[LaLa-World]](월드모델)와 같은 조직 3번째 소스, 축은 "잠재 월드모델" → "실도시 에이전트 시뮬레이션".

## 🔄 2026-12-08
- 🆕 [[Seoul-Drive-Model]] (arXiv 2612.11222 · 업보트 84 · 12-08 페이지 2위 · 게재 12-07 — 볼트 arXiv XML 실측 일치) — NAVER AI Lab · 서울 차선 지도·신호·교통량 공공데이터 기반 **주행 월드모델**. 자연어 가정 질문("구급차 접근 시 차량들이 어떻게 비키나") → LLM 서버 에이전트(Claude Opus)가 실행 프로그램으로 변환·수정, 주변 차량은 클라이언트 에이전트(Gemma-4-31B)가 운전, 생성기(Cosmos3-Nano · H100 16장 · 2만 스텝)가 임의 차량 시점으로 렌더, Consensus Cache로 시점 간 외형 일관성(제거 시 FID 23.68→31.10). 표 3: 통과율 0.781/0.762/0.633 vs 최고 베이스라인 0.529/0.594/0.383. 🏆 [[자기제한-명시]] 긍정 후보(한계 절 — 차선 지도·신호·거리뷰 있는 도시에서만 가능 · 3D 박스 검출 오류로 차량 갑작 등장·소실) · 자체 벤치(Seoul-Request-Bench) + LLM 출제→VLM 채점 구조 주의. 📌 [[Seoul-World-Model-2]]와 3일 간격 쌍둥이 — 같은 조직이 "관광/지리 시뮬"와 "주행 월드" 두 축을 동시 진출 · 볼트 사용자(서울) 직결 4번째 소스.

## 🔄 2026-12-09
- 🆕 [[MetroMesh]] (arXiv 2612.13005 · 업보트 35 · 게재 12-08 — 볼트 arXiv XML 실측 일치 · GitHub ★13 실측) — NAVER AI Lab · 소수 항공 사진에서 **장면별 최적화 없이** 미터 스케일 도시 메시 생성: 겹치는 청크 단위 복셀 점유 → 텍스처 메시 이어붙임 · **마스크된 복셀 토큰 복원 학습으로 고층 건물 뒤 미관측 영역 채움**. 초록 수치: 학습에 없던 3개 도시 극소 시점에서 도시별 최고 기준선 대비 Chamfer 26–66% 감소 · 증류판은 2DGS 대비 1.2–2.0배 빠름. 🔴 초록만 확인 · 미관측 영역 채움은 "생성"이지 "관측"이 아님(볼트 경계 주의).
- 🎯 같은 조직 **5번째 소스** — LaLa-World(잠재 월드모델) → Seoul-World-Model-2(실도시 시뮬) → Seoul-Drive-Model(주행 월드) → **MetroMesh(항공 도시 재구성)**: 축이 "생성·시뮬"에서 "관측→재구성"으로 확장. 서울 전용이 아니라 **미학습 도시 일반화**가 첫 정량 대상이라는 점에서 이전 4건과 축이 다름 — 도시 스케일 3D 재구성 신규 진출, 볼트 [[slam-3dgs]] 도메인 소스.
