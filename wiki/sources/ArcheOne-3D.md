---
title: "ArcheOne-3D — 이미지+지시로 3D 바운딩박스를 직접 출력하는 3D 네이티브 MLLM"
type: source
domain: slam-3dgs
tags: [slam-3dgs, hf-paper, 3d-grounding, mllm, vla, robotics, dataset]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/papers/2612.19038, https://github.com/ArcheOne-AI/ArcheOne-3D]
reliability: high
---

**논문**: ArcheOne-3D: Grounding Any 3D Object in the Wild · arXiv 2612.19038 · HF 업보트 **38**(볼트 API 재확인) · ArcheOne-AI · 코드 공개 github.com/ArcheOne-AI/ArcheOne-3D · HF API 초록 열람

## 핵심 인사이트
> [!insight] MLLM의 "2D 중심성"을 3D 좌표 직출력으로 접는다 — 깊이 입력은 선택
> 이미지 + 자연어 지시를 받아 해당 객체의 **3D 바운딩박스를 직접 출력**하는 3D 네이티브 MLLM(깊이맵은 선택적으로 사용). 데이터셋: 이미지·깊이맵 **858K장**, 3D 박스 **4.69M개**, 지시-응답 **8.50M쌍**. 4개 그라운딩 벤치에서 단안 3D 그라운딩 전문 모델·공간이해 모델 대비 우위(초록 주장). 이를 기반으로 한 VLA가 RoboTwin2.0 성공률 **+4.2%** — 3D 그라운딩이 VLA의 하위 계층으로 들어가면 조작 성공률로 이어진다는 체인. [[OpenSpatial]] · [[Agentic-Geometric-Perception]] 계열. 볼트 [[3DGS]] 관점에서는 "생성-굽기"와 반대편: **인식의 3D 좌표화**.

> [!question] 미해결 (초록 범위 밖)
> 실시간성(30fps+) · 입력 카메라 파이프라인 형식 · "Any in the Wild"의 도메인 분포 — 본문 판독 필요. 코드 공개 범위(가중치 포함 여부)도 레포 확인 필요.

## 도메인별 추출 (slam-3dgs 템플릿)
- **현재 SOTA 좌표**: 단안 3D 그라운딩에서 전문 모델 대비 우위 주장 — 수치 표는 본문(초록에 정량 상대 서술만, 기준 모델명 미기재).
- **실시간 가능성**: 미확인 — MLLM 직출력 구조상 프레임레이트는 본문 확인 필요.
- **카메라 파이프라인**: 이미지(+선택 깊이맵) 입력 — 깊이 카메라 없는 단안 케이스도 지원 구조.
- **응용 가능성**: 로봇 조작(VLA +4.2%) · 3D 씬 편집 · 내 카메라 파이프라인의 객체 좌표화 계층.
- **필수 레퍼런스**: 본문 + ArcheOne-AI 레포.

## 관련 페이지
- [[VLA]] — 하위 그라운딩 계층 체인 (+4.2%)
- [[OpenSpatial]] · [[Agentic-Geometric-Perception]] — 공간이해 계열
- [[AuxGeoWAM]] — 같은 배치, 조작 쪽 정밀 기하
- [[3DGS]] — 인식 vs 생성 좌표

## 원본
- 출처: https://huggingface.co/papers/2612.19038
- 신뢰도: ⭐⭐⭐ (HF 업보트 38 · 코드 공개 · 초록 열람 — 본문·벤치 표 미판독)
