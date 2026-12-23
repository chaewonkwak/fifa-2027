# 확인 목록 — /womens-world-cup-2027-groups/ (Q002, 추첨 결과, E001 후보)

> **2026-12-23 갱신: VERIFY 0.** 조 A~H = fifa.com "Everything you need to know" (사람 Claude 브라우저 확인 12-23). 12-07 포트와 대조: 조마다 포트 1·2·3·4에서 1팀씩, 플레이오프 자리 3개(A·D·E)가 Pot 4 자리 — 일치. 조 안 순서는 "FIFA가 적은 순서"로만 씀 (A1~A4 위치라고 쓰지 않음). 관문 dry-run auto, 임시 빌드+check_site 0 blocker. 발행 순서: Q009보다 먼저 (W52-P1-1)

> drafts/는 빌드되지 않는다. 사람용. 에이전트는 fifa.com을 읽지 못한다 (JavaScript 페이지, 빈 응답 2026-12-23).

## 0. 사람이 FIFA에서 직접 확인할 것 (VERIFY 1개)

| 확인할 것 | 어디서 | 초안에 넣을 것 |
|---|---|---|
| 8개 조 A~H 팀 (조 안 순서 A1~A4, 플레이오프 자리 표기 그대로) | fifa.com "USA to rematch Sweden as gripping groups set" (final-draw-results-group-stage) 또는 "Everything you need to know"의 조 목록 | "All eight groups" 표의 … 칸 채우기 → VERIFY 주석 삭제. 결과 기사에서 읽었으면 Sources에 한 줄: `- FIFA: [USA to rematch Sweden as gripping groups set](https://www.fifa.com/en/tournaments/womens/womensworldcup/brazil-2027/articles/final-draw-results-group-stage), <기사 날짜>, teams in each group — FIFA checked (checked YYYY-MM-DD) · FIFA original, Claude browser check` |

조 안 순서를 원문에서 알 수 없으면 알려 주세요 ("position order" 문구를 바꿈).

## 1. 값별 출처

| 내용 | 근거 |
|---|---|
| 추첨 12-11 리우, Brazil A1, 연맹·UEFA 규칙, 상위 4팀 경로, 플레이오프 날짜, 브라질 3경기 | inside.fifa.com 2026-11-11 (에이전트 fetch) |
| 포트 4×8, 12-07 랭킹, 플레이오프 자리 3개, 플레이오프 본선 추첨 12-10, A~H | fifa.com 포트 기사 2026-12-07 (사람 브라우저 확인 12-08) |
| 조 8개×4팀, 조 상위 2팀 진출, 토너먼트 라운드 | fifa.com Everything you need to know (사람 브라우저 확인 12-22) |
| 다음 일정판은 추첨 뒤 | inside.fifa.com 2026-08-20 |

## 2. 일부러 뺀 것
- 조별 전망·"죽음의 조" 같은 평가 (출처 없는 판단)
- 브라질 외 팀의 경기 날짜·장소 (FIFA 새 일정판 확인 전)

## 3. E001·발행 순서
- 본문 링크: /schedule/, /kickoff-times/, /articles/ 만 (E001 글 링크 없음, 관문 규칙 D 통과). Q009(대회 방식)도 발행되면 E001 글이라 링크하지 않았다
- drafts/에 Q009(womens-world-cup-2027-format)와 같이 있으면 슬롯은 **알파벳 순으로 format을 먼저** 발행한다. 조 편성 글을 먼저 내고 싶으면 Q009 머지를 한 슬롯 늦추면 된다
