# 확인 목록 — /womens-world-cup-2027-draw/ (Q010, 조 추첨 전 해설, E001 후보)

> **2026-12-08 갱신: VERIFY 2개 해소 (사람 지원 — Claude 브라우저로 FIFA 원문 확인).** 포트 4개 팀 목록 + 8개 조(A~H)·조당 4팀: fifa.com "Pot allocation for Women's World Cup 2027 draws confirmed" (2026-12-07). 브라질 조별 3경기는 inside.fifa.com 2026-11-11 보도자료(에이전트 fetch로 본문 읽음)에 있어 그 출처 줄로 유지. VERIFY 0, 관문 dry-run auto, 임시 빌드 + check_site 0 blocker

> drafts/는 빌드되지 않는다. 사람용. 출처 등급 규칙: seo-agent `docs/CONTENT_LAB.md` 2-1.
> **목표: 12-11 추첨 전에 발행.** 슬롯: 2026-W50-P1-1 = 12-08 19:29 ET (12-09 00:29 UTC), 2026-W50-P1-2 = 12-10 19:25 ET (12-11 00:25 UTC). 둘 다 추첨(12-11 11:30 ET) 전.
> **VERIFY 2개가 남아 있으면 슬롯 관문이 PR로 보내고, 머지된 초안이 다시 막히면 그 슬롯은 발행하지 않는다.** → 아래 0번을 채우고 VERIFY 주석을 지운 뒤 main에 머지해야 슬롯에서 자동 발행된다.

## 0. 먼저: 사람이 FIFA에서 직접 확인할 것 (VERIFY 2개)

| # | 확인할 것 | 어디서 | 초안에 넣을 것 |
|---|---|---|---|
| 1 | **포트별 팀 이름 8개씩** (Pot 1: Brazil + 7, Pot 4: 5팀 + 플레이오프 자리 3개) | fifa.com "Pot allocation for Women's World Cup 2027 draws confirmed" (12-07 랭킹 뒤 발표). 에이전트 fetch는 빈 페이지 | "How the four pots are made" 표 아래에 포트별 팀 목록 (표 또는 목록). Sources에 한 줄: `- FIFA: [Pot allocation for Women's World Cup 2027 draws confirmed](https://www.fifa.com/en/tournaments/womens/womensworldcup/brazil-2027/articles/procedures-pots-final-draw-play-off), <기사 날짜>, teams in each pot — FIFA checked (checked YYYY-MM-DD)` |
| 2 | **조 수 = 8개 조(A~H), 조당 4팀** | FIFA 추첨 절차 PDF (inside.fifa.com 보도자료의 링크 "DRAW PROCEDURES for the FIFA Women's World Cup 2027") | 맞으면 VERIFY 주석만 지움 (원하면 3단계 문장 끝에 "so each of the eight groups (A to H) has one team from each pot" 추가). 다르면 알려 주세요 |

## 1. 값별 출처 (에이전트 확인, 2026-12-08)

| 내용 | 등급 | 근거 |
|---|---|---|
| 추첨 12-11(금) 13:30 현지·17:30 CET, Rio MAM | 1순위 FIFA | inside.fifa.com 2026-11-11 보도자료 (에이전트 fetch로 본문 읽음) |
| 플레이오프 본선 추첨 12-10 11:00 현지, 플레이오프 2027-02-23~03-06, 마지막 3자리 | 1순위 FIFA | 같은 자료 |
| 포트 4개×8, 포트 채우는 순서, 12-07 랭킹, Pot 4 = 5팀 + 자리 3개 | 1순위 FIFA | 같은 자료 |
| Brazil A1, Pot 1 나머지 7팀 → 이후 포트 순서, 포트 비운 뒤 다음 | 1순위 FIFA | 같은 자료 (인용 "Each pot will be emptied before the next one is drawn") |
| 같은 연맹 한 조 1팀 원칙, UEFA 11(최대 12)팀, 조당 UEFA 1~2팀 | 1순위 FIFA | 같은 자료 |
| 상위 4팀 경로 분리 (1·2위, 3·4위 반대 경로, 조 1위면 결승 전 못 만남) | 1순위 FIFA | 같은 자료 |
| Brazil 조별 3경기 (6-24 Maracanã, 6-29 Arena Itaquera, 7-4 Estádio Nacional) | 1순위 FIFA | 같은 자료 |
| UTC 16:30, ET 11:30, PT 8:30 | 계산 | 17:30 CET(UTC+1)에서 변환 |

## 2. 일부러 뺀 것

- 공 색깔 등 행사 연출: 에이전트가 원문에서 직접 읽지 못함
- "조마다 포트별 1팀": 조 수(0번 2)가 확인되면 넣을 수 있음
- 추첨 결과 예상·전망: 출처 없는 추정이라 쓰지 않음 (결과는 Q002 별도 글)

## 3. E001

- 발행되면 파이프라인이 E001에 배정 (평소대로). 이 글 본문은 E001 글을 링크하지 않는다 (관문 규칙 D 통과 확인). 링크: /schedule/, /kickoff-times/ (런칭 페이지)
