---
title: ACE-Music
type: entity
domain: ai-news
tags: [ai-news, entity, org, music-generation, huggingface-org]
created: 2026-12-15
updated: 2026-12-15
sources: [ACE-Music-V1-Flash.md]
reliability: medium
---

# ACE-Music

HF 조직 `ACE-Music`. 볼트 최초 등재(12-15 배치) — [[ACE-Music-V1-Flash]](text-to-audio · dl30 5,367 · ♥764 · 생성 2026-12-11)로 등장.

## 볼트 관측

- **[[ACE-Music-V1-Flash]]** — Qwen3.5-2B-Base를 루프 트랜스포머로 개조("Loop Is All You Need")해 최대 10분 48kHz 스테레오 곡 생성. 30개 언어 보컬. ABC 악보 선작성 → 토큰 렌더. 카드가 WildSongBench 83.28(오픈웨이트 최고 주장)·재현 문서(REPRODUCE.md) 동봉. v1은 AA(ArtificialAnalysis) 보컬 리더보드 1위 표방(볼트 미검증) — Flash는 "로컬 추론 에디션" 포지션(8GB GPU · Apple silicon · AMD · CPU).

## 관찰

- ⚖️ 조직 실체(법인 · 팀 규모 · v1과 Flash의 관계)는 카드에서 확인 불가 — 단일 소스, 신뢰도 medium.
- [[magenta-realtime-3]](Google DeepMind · 실시간 반주)과 같은 오디오 축이나 성격이 다름 — 이쪽은 곡 일괄 생성 + 스트리밍 빠름(5090 첫 오디오 4.4초).
- 라이선스가 커뮤니티 전용 — 상업 이용 조건은 LICENSE 파일 별도 확인 필요([[Google]] TimesFM의 코드/가중치 이중 라이선스 전례와 같은 층 조심).

## 관련 페이지
- [[ACE-Music-V1-Flash]] · [[루프-트랜스포머]] · [[magenta-realtime-3]] · [[audiocraft]] · [[youtube-agent-skill]] · [[ai-news]]
