---
title: Seoul World Model 2 (SWM2) — 자연어 질의를 지리정보로 시나리오·카메라 경로까지 계획하는 도시 시뮬레이션
type: source
domain: video-saas
tags: [video-saas, world-model, naver, agentic-planning, geodata, camera-path, self-limiting]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/papers/2612.05086]
reliability: medium
---

# Seoul World Model 2 (SWM2) — arXiv 2612.05086

**URL**: https://huggingface.co/papers/2612.05086 (볼트 arXiv XML 확인 — *"Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky"* · 12-03)
**지표**: 업보트 69(12-04 페이지 2위) · 소속 **NAVER AI Lab** · 코드 https://github.com/naver-ai/seoul-world-model-2(★11) · 백본 Cosmos3-Nano 16B

## 핵심 인사이트
> [!insight] **"영상 생성"이 아니라 "영상 생성 전의 에이전트 계획"이 본체다 — SaaS 워크플로 관점의 재배치**
> 파이프라인: 자연어 질의("이 거리가 침수되면?") → 에이전트가 **건물·지형·장소 DB**(서울 관광 API · 상권정보 · 국토부 건물 GIS · OSM · Copernicus DEM)로 시나리오 범위를 정하고 **고도에 맞는 카메라 경로**까지 계획 → 참조 이미지 편집으로 시뮬레이션 초안 → 월드모델이 사이 동역학을 합성. 🎯 **[[video-saas]] 템플릿 관점**: 이건 "프롬프트 → 영상"이 아니라 **"질의 → 계획(도구·DB 호출) → 촬영 설계 → 렌더"** 의 4단 에이전트 워크플로다 — 영상 SaaS의 자동화 병목이 생성 모델에서 **계획 계층**으로 이동 중이라는 설계 증거. 희소 항공 파노라마에서 비행 영상 합성 + 지상·항공을 같은 카메라 스케일로 공동 학습.

> [!insight] 🏆 **[[자기제한-명시]] 긍정 — 전작 대비 퇴보까지 표에 ▼로 명시 + 개선의 귀속 문제를 표 15가 드러낸다**
> 볼트 초록 XML + 수집기 HTML 판독: 초록의 "거리 FVD −27.3% · 항공 카메라 오차 −65.9%"는 **TF 설정 한정 수치**(511.80→372.15 · 0.2504→0.0853)이고, **표 2에 SWM1 대비 퇴보 행을 ▼로 직접 표기**(SF 거리 mLPIPS 0.4951→0.5084 · TF 거리 CamErr · 항공 PSNR 13.85→13.62). 🏆 **그리고 표 15가 남긴 질문**: 백본을 Cosmos-Predict 2.5 2B → Cosmos3-Nano 16B로 바꾸는 것만으로 항공 FVD 453.3→312.0 — **개선분의 상당 부분이 방법이 아니라 백본 크기의 몫일 수 있다**([[복합지표-분해]] "귀속" 축). 또한 **Lyra 2.0이 항공 CamErr 0.0556 · 거리 FID 34.66으로 SWM2보다 우수** — 신규가 전면 우위가 아님을 논문이 공개.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 도시 단위 재난·도시계획 시각화용 연구 데모. **지오데이터가 서울 공공 API에 묶여 있다** — 타 도시 이식은 데이터 확보가 관건(한국 사용자에게는 오히려 직결 강점).
- **워크플로우 참고**: 질의 → 시나리오 범위 결정(DB) → 카메라 경로 계획(고도) → 참조 편집 → 동역학 합성. 카메라 경로를 "모델에 맡기지 않고 계획 계층이 정한다"는 설계는 영상 자동화 파이프라인의 참조 패턴.
- **경쟁 우위 빈틈**: 실시간성 수치 없음(연구 데모). 상업 워크플로 적용은 데이터 라이선스(공공 API 이용약관) 확인 필요 — 볼트 미확인.

## 관련 페이지
- [[NAVER]] — 소속(NAVER AI Lab)
- [[자기제한-명시]] — 전작 대비 퇴보 ▼ 명시
- [[복합지표-분해]] — 백본 교체 효과의 귀속 문제
- [[Cosmos]] 계열 백본 — 🟡 볼트 독립 페이지 유무 확인 필요
- [[video-saas]] · [[slam-3dgs]] — 지리·항공 관점 교차

## 원본
- 출처: https://huggingface.co/papers/2612.05086
- 검증: arXiv XML 제목·게재일 실측(2026-12-05 일치) · 본문 표 2·3·14·15 수치는 수집기 HTML 판독 인용
- 신뢰도: ⭐⭐ (NAVER AI Lab · 표 ▼ 자기공개 우수 · 볼트 본문 직접 판독 미실시 · 실시간성 수치 0)
