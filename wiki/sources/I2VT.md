---
title: I2VT — 영상 없이 이미지 편집기로 영상 편집기를 개선 (Image-to-Video Transfer)
type: source
domain: video-saas
tags: [video-saas, video-editing, distillation, image-editing, transfer-learning, benchmark]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# I2VT — 이미지 편집 능력을 영상 편집기로 전이하는 증류

**URL**: https://huggingface.co/papers/2611.34941 (arXiv 2611.34941 · "Improving and Expanding Video Editing Capabilities Without Videos")
**지표(볼트 2026-11-30 API 실측)**: 업보트 **49** (수집기 11-29 47 → +2) · 소속 **Carnegie Mellon University SCS** · 저자 7명 · githubRepo `HorizonWind2004/i2v-transfer` ★ **53** (수집기 51 → +2) · Apache-2.0

> [!insight] 핵심 인사이트 — **새 쌍 영상 데이터 없이 이미지 쪽 능력을 영상으로 옮긴다**
> 영상 편집기가 이미지를 "1프레임 영상"으로 편집하게 하고, **매 디노이징 단계에서 이미지 편집기가 예측을 안내하는 증류**(Image-to-Video Transfer) — 새 쌍 영상 데이터 · 구조 변경 없이 **이미지만으로 사후학습**. 테스트 시엔 전체 클립에 그대로 적용. 행동 변경 · 표정 변경 · 몸동작 · 장면 재조명 4과제를 더한 **OpenVE++ 벤치 공개**.
> 🎯 **"쌍 데이터가 없는 도메인으로 능력을 옮기는 저비용 경로"** — 쇼츠 후편집 기능(표정 · 동작 변경)을 이미지 편집기 생태계에서 끌어오는 방법론.

> [!warning] 지는 행 — 전이 비용은 충실도에 붙는다
> **본문 표 1·2 (심판 Gemini 2.5 Pro · 1–5점)**: 기본 편집 종합 Bernini-R-1.3B 3.10 → **3.48** · VideoCoF 2.29 → **3.19** · Bernini-R-14B 3.33 → 3.68, 신규 과제 종합 1.66 → 2.99 · 1.17 → 3.33 · 2.25 → 3.27.
> **지는 행**: VideoCoF Local Add 2.50 → 2.51 (사실상 무변화). **표 9 분포 밖 IVEBench**: 종합은 VideoCoF 52.9 → 68.2로 크지만 Bernini-R-14B는 71.0 → 71.5에 그치고, **Bernini-R-1.3B는 충실도 80.2 → 77.1 · 영상 품질 79.3 → 79.1 하락**(14B 영상 품질 78.7 → 78.4). 신규 과제 점수도 몸동작 2.18–2.91로 여전히 낮음.
> 📌 **전이의 대가가 분포 밖 충실도 하락으로 나타난다** — 결과 검수가 필요한 이유를 표가 직접 보여준다.

## 도메인별 추출 (video-saas)

- **기능 벤치마킹**: 표정 · 동작 변경을 **이미지 편집기 프롬프트로 지시** — 내 SaaS 후편집 기능의 프롬프트 인터페이스 설계 참고.
- **크리에이터 인사이트**: 편집 기능의 병목은 영상 쌍 데이터 확보가 아니라 **지시를 지각하는 능력** — 이미지 편집 생태계가 이미 그 능력을 갖고 있다.
- **프롬프트 패턴**: 이미지 편집기의 편집 지시가 1프레임 → 전체 클립으로 확산된다 — 프롬프트 재사용 경로.
- **실용성**: Apache-2.0 코드 ★53 — OpenVE++ 벤치가 평가 기준선으로 즉시 쓸 수 있는 형태.
- **신뢰도**: ⭐⭐ 표 수치는 수집기 판독 인용 · 심판 단일(Gemini 2.5 Pro) · 업보트 49.

## 관련 페이지
- [[Carnegie-Mellon-University]] — 소속 (🆕 엔티티)
- [[I2VT 관련]] — [[VibeVideoAgent]] 같은 배치 video-saas (편집 vs 제작 QA)
- [[Minimax-H3-Turbo-Fusion]] — 영상 편집/변환 계열 소스
- [[video-saas]] · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.34941 · https://github.com/HorizonWind2004/i2v-transfer
- 검증: 볼트 HF papers API(2026-11-30) 업보트 49 · githubRepo 일치 · GitHub API ★53 · Apache-2.0 일치. 표 1·2·9 수치는 수집기 11-29 판독 인용
- 신뢰도: ⭐⭐ (업보트 49 · ★53 · 볼트 직접 본문 판독 없음)
