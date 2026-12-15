---
title: "ACE-Music-V1-Flash — Qwen3.5 2B 루프 트랜스포머 노래 생성(재생보다 빠른 스트리밍)"
type: source
domain: ai-news
tags: [ai-news, hf-model, music-generation, looped-transformer, text-to-audio, streaming, shorts-bgm]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/ACE-Music/ACE-Music-V1-Flash, https://github.com/ACE-Music/ACE-Music-V1-Flash]
reliability: high
---

**모델**: ACE-Music/ACE-Music-V1-Flash · 다운로드 **5,367**(30일) · ♥**764**(볼트 API 재확인) · text-to-audio · 커뮤니티 라이선스 · 생성 2026-12-11 · 베이스 Qwen3.5-2B-Base · 카드 전문 열람(12,464B) · 코드는 별도 GitHub 레포 공개 · HF Space 제공

## 핵심 인사이트
> [!insight] 2B를 루프로 돌려 10분짜리 곡을 재생보다 빨리 쓴다 — "큰 모델"이 아니라 "다시 방문하는 작은 모델"
> Qwen3.5 2B를 **루프 트랜스포머**로 개조("Loop Is All You Need"). 설명+선택 가사 → 계획 → **ABC 악보(멜로디·코드 선작성·편집 가능)** → 초당 25개 음악 토큰. 최대 **10분 48kHz 스테레오**, **30개 언어** 보컬(한국어 포함) 또는 연주곡. 스트리밍: RTX 5090 첫 오디오 **4.4초**(M5 Max 10.7초), 3분 40초 곡을 **55초**에 완성 — RTX 5090에서 재생보다 8배 빠름(16GB Radeon에서도 1.2배). 8GB GPU · Apple silicon · AMD · CPU 지원. 벤치(카드, YuE2 논문 방식): WildSongBench 종합지수 **83.28**(오픈웨이트 최고 — Mureka 9 83.94가 유일하게 높으나 첫 오디오 16초로 느림) · SongBench **6.582**(YuE2 6.494) · Q3O **4.791**(오픈웨이트 최고). [[루프-트랜스포머]] 신설 — 같은 배치 [[Inkling-2-Mini-Base]]의 가중치 공유 루프와 [[ZAYA1.5-8B-Diffusion]]의 단일 forward 드래프트-검증까지, **"가중치를 여러 번 방문"이 3건 동시 도착**.

> [!note] 실용성 좌표
> 쇼츠 BGM·가사곡을 로컬에서 바로 뽑는 수준 — [[youtube-agent-skill]](같은 배치)의 제작 파이프라인에 BGM 공급처로 직결. ABC 악보 중간 표현은 [[코드-중간표현]]의 음악 버전: 틀린 부분을 악보에서 고치고 렌더는 한 번. ACE Music v1이 AA(ArtificialAnalysis) 보컬 리더보드 1위 표방(Flash는 로컬 추론 에디션).

> [!warning] 라이선스
> 커뮤니티 라이선스(ace-music-v1-flash-community-license) — 상업 이용 조건은 LICENSE 파일 판독 필요. 카드 전문에 라이선스 전문 없음.

## 도메인별 추출
- **신뢰도**: dl30 5,367 · ♥764(6일차 — 생성 12-11, dl:♥ 비율 7.0:1) · 코드 공개 · 벤치 방법론 공개(REPRODUCE.md — 프롬프트·시드·스코어러 공개). 자사 벤치지만 재현 문서 동봉.
- **즉시 활용**: YES — 8GB GPU 이상에서 로컬 생성. 쇼츠 BGM 1건 실험 가능.
- **6개월 영향**: 음악 생성의 "품질 1위"가 아니라 "품질 상위 + 재생보다 빠름"의 조합이 로컬 오디오의 기준점이 되는지.
- **대체 관계**: [[audiocraft]](기준선-재부상 대상) · Mureka(클라우드) — 로컬 음악 생성 좌표 재작성.
- **허와 실**: WildSongBench 192 프롬프트(94 중국어 · 98 영어) — 한국어 품질은 벤치 분모 밖.
- **액션**: 라이선스 확인 후 쇼츠 BGM 스모크 1건.

## 관련 페이지
- [[루프-트랜스포머]] — 신설 개념(ACE-Music · Inkling · ZAYA1.5)
- [[audiocraft]] — 로컬 음악 생성 기존 좌표
- [[youtube-agent-skill]] — 쇼츠 파이프라인 결합(같은 배치)
- [[Inkling-2-Mini-Base]] · [[ZAYA1.5-8B-Diffusion]] — 같은 배치 루프/재방문 계열
- [[코드-중간표현]] — ABC 악보 중간 표현 대응

## 원본
- 출처: https://huggingface.co/ACE-Music/ACE-Music-V1-Flash
- 신뢰도: ⭐⭐⭐ (카드 전문 열람 · 재현 문서 공개 · 코드 공개 — 자사 벤치)
