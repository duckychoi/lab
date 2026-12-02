---
title: "Video Models as Generative Renderers — 비디오 생성의 '내용 발명' → '명세 충실 렌더링' 이동 서베이 (arXiv 2612.02428)"
type: source
domain: video-saas
tags: [video-saas, survey, video-generation, world-model, workflow]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2612.02428]
reliability: medium
---

**HF 업보트**: 94(볼트 12-02 실측 — 수집기 89 보고, 정상 증가) · 큐레이션 저장소 GenRender-Hub/Awesome-Generative-Renderers ★62(볼트 12-02 실측 — 수집기 ★22) · 프로젝트 https://genrender-hub.github.io/ · 소속 CUHK 외(저자 42명) · 게재 2026-12-01

## 핵심 인사이트
> [!insight] 비디오 모델의 역할이 "무엇을 만들까"에서 "정해진 명세를 충실하게 렌더링"으로 이동 중 — 입력을 명세 사다리 T0–T3로 정리하면 파이프라인 설계 언어가 생긴다
> 340편 이상 종합 · 대표 시스템 72개 비교 서베이. 명세 사다리: T0 텍스트 · T1 주체 레퍼런스 · T2 이미지/클립/오디오/타임드 텍스트 조합 · T3 외부에서 구성된 구조(3a 생성 전 고정 클립 / 3b 진화하는 상태 스트리밍).

## 도메인별 추출 (video-saas)
- **워크플로우 관점**: 무엇이 나오고 어떻게 전개되는지는 상류(프롬프트 · 레퍼런스 · 게임엔진 · 시뮬레이터 · 아티스트 프록시)에서 정해지고, 비디오 모델은 나머지 디테일만 채우는 "생성형 렌더러"로 쓰이고 있다 — 레퍼런스 · 타임드 자막 · 오디오를 조합하는 숏폼 영상 파이프라인을 T2/T3a 용어로 정리하는 지도.
- **근거 수치(표 2)**: 편집 가능한 Blender 장면을 먼저 만들고 리스타일하면 PhyGenBench 0.475 → 0.558, 프록시 조건 모델이 PROWBench 40장면 중 38장면에서 카메라 전용 월드모델보다 엔티티 배치 정확(단 장기 롤아웃은 여전히 어려움 — 표 병기).
- **표 1**: 숏폼 드라마(캐스트 외형 · 목소리 · 샷 스크립트를 스튜디오가 상류에서 확정 → T1/T2/T3a) 등 응용별 상류 명세 정리.
- **허와 실**: 실험 0건(서베이) — 수치는 인용 기반. 9장에서 반대 입장("비디오 모델이 범용 시각 기반모델이 된다", Veo 3 사례)을 가장 강한 형태로 제시하고 **분리가 다시 end-to-end로 합쳐질 측정 가능한 조건 3개**를 정의 — 자기 프레임의 반증 조건을 명시.
- **기능 벤치마킹**: 내 영상 파이프라인의 입력 조합이 어느 단계(T0–T3)에 해당하는지 진단 도구로 사용.

## 관련 페이지
- [[CUHK]] · [[MiniMax-H3]] (레퍼런스 조건 생성 모델 — T1/T2 구현체) · [[Diffusion-월드모델]] · [[video-saas]]

## 원본
- 출처: https://huggingface.co/papers/2612.02428 · https://github.com/GenRender-Hub/Awesome-Generative-Renderers
- 확인 범위: HF papers API(업보트) · GitHub API(★) 12-02 실측 / 표 1·2·9장은 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 94 · ★62)
