# spohub/json — 스포츠 일정·스코어 정적 JSON API

한국 국내 위주 5개 종목(**축구 · 야구 · 농구 · 배구 · MMA**)의 경기 일정, 스코어, 진행 상태를
정적 JSON 파일로 제공하는 **비공식** 저장소입니다.
데스크탑 웹이나 모바일 앱에서 별도 키·인증 없이 `GET` 요청으로 바로 불러다 쓸 수 있습니다.

- 기준 시각: **2026-12-27 09:40 KST** (`updatedAt`)
- 수집 기간: **2026-12-26(어제 결과) ~ 2026-12-30(향후 경기)**, 야구·MMA는 확인된 2027년 1월(개막전 포함) 일정 포함
- 시간대: 모든 시각은 `Asia/Seoul` 기준 ISO 8601(`+09:00`)입니다.

## Raw JSON 엔드포인트

GitHub Raw에서 바로 받아갈 수 있습니다. (기본 브랜치 `main`)

| 파일 | 내용 | Raw URL |
| --- | --- | --- |
| `index.json` | 전체 메타데이터·종목별 파일 경로·경기 수 요약 | https://raw.githubusercontent.com/spohub/json/main/index.json |
| `data/all.json` | 5개 종목 통합(종목별 묶음 + 시간순 전체 이벤트) | https://raw.githubusercontent.com/spohub/json/main/data/all.json |
| `data/soccer.json` | 축구 (K리그1·2) | https://raw.githubusercontent.com/spohub/json/main/data/soccer.json |
| `data/baseball.json` | 야구 (KBO) | https://raw.githubusercontent.com/spohub/json/main/data/baseball.json |
| `data/basketball.json` | 농구 (KBL·WKBL) | https://raw.githubusercontent.com/spohub/json/main/data/basketball.json |
| `data/volleyball.json` | 배구 (V-리그 남자부·여자부) | https://raw.githubusercontent.com/spohub/json/main/data/volleyball.json |
| `data/mma.json` | MMA (ROAD FC·UFC 등) | https://raw.githubusercontent.com/spohub/json/main/data/mma.json |
| `data/naver-game-apis.json` | 네이버 스포츠 2026-12-28 ~ 2027-01-03 전체 종목 경기 목록과 경기 상세 API 주소 (216건) | https://raw.githubusercontent.com/spohub/json/main/data/naver-game-apis.json |

```bash
curl -s https://raw.githubusercontent.com/spohub/json/main/data/basketball.json
```

```js
const res = await fetch('https://raw.githubusercontent.com/spohub/json/main/data/all.json');
const data = await res.json();
const todays = data.events.filter(e => e.startTime?.startsWith('2026-12-27'));
```

## 저장소 구성

```
index.json              전체 메타데이터 + 종목별 파일·경기 수 요약
data/soccer.json        5개 종목별 파일 (단일 종목)
data/baseball.json
data/basketball.json
data/volleyball.json
data/mma.json
data/all.json           5개 종목 통합 파일
data/naver-game-apis.json  네이버 스포츠 일주일치 전체 종목 경기 API 주소 목록
README.md
```

## 스키마

### 공통 (종목별 파일 `data/*.json`)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `schemaVersion` | string | 스키마 버전 (현재 `1.0.0`) |
| `updatedAt` | string | 데이터 갱신 시각 (ISO 8601, `+09:00`) |
| `timezone` | string | 항상 `Asia/Seoul` |
| `sport` | string | `soccer` \| `baseball` \| `basketball` \| `volleyball` \| `mma` |
| `label` | string | 종목 한글 이름 (`축구` 등) |
| `events` | array | 경기·대회 배열 |
| `notes` | string[] | 수집 기준·제외 항목 등 참고 메모 (선택) |
| `seasonStatus` | string | `in_season` \| `offseason` (비시즌 종목만) |
| `seasonInfo` | object | 시즌 종료·다음 시즌 정보 (비시즌 종목만) |

### 구기 종목 이벤트 (`soccer` · `baseball` · `basketball` · `volleyball`)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | string | 고유 ID (`{league}-{YYYY-MM-DD}-{home}-{away}` 형태) |
| `sport` | string | 종목 키 |
| `league` | string | 리그명 (`KBL`, `WKBL`, `V-리그 남자부`, `KBO` 등) |
| `season` | string | 시즌 (`2026-27`, `2027` 등) |
| `round` | string | 라운드·구분 (`3R`, `4R`, `정규시즌 개막전` 등) |
| `startTime` | string | 경기 시작 시각 (ISO 8601, `+09:00`) |
| `status` | string | `scheduled` \| `live` \| `finished` \| `postponed` \| `canceled` |
| `statusDetail` | string | 상태 상세 (`예정`, `종료`, 진행 중이면 `3Q 05:12` 등) |
| `venue` | string | 경기장 |
| `broadcast` | string[] | 중계 채널·플랫폼 (확인된 경우에만 포함) |
| `home` | object | `{ "name", "shortName", "score" }` — 홈팀 |
| `away` | object | `{ "name", "shortName", "score" }` — 원정팀 |
| `setScores` | string[] | 세트별 점수 (`"25-21"` 형식, 홈-원정 순서). **배구만** |
| `sourceUrl` | string | 확인에 사용한 출처 페이지 |

`score`는 경기 전이면 `null`, 종료된 경기는 숫자입니다.

### MMA 이벤트 (`data/mma.json`)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | string | 고유 ID |
| `sport` | string | `mma` |
| `league` | string | 단체명 (`ROAD FC`, `UFC` 등) |
| `eventName` | string | 대회명 |
| `startTime` | string | 대회 시작 시각 (ISO 8601, `+09:00`) — 첫 경기(언더카드) 기준 |
| `status` | string | `scheduled` \| `live` \| `finished` \| `postponed` \| `canceled` |
| `statusDetail` | string | 상태 상세 (예: `예정 (언더카드 07:00 / 메인카드 10:00 KST)`) |
| `venue` | string | 개최지 |
| `broadcast` | string[] | 중계 채널·플랫폼 |
| `bouts` | array | 경기 목록 |
| `sourceUrl` | string | 출처 페이지 |

**bout 필드**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `order` | number | 경기 순서 (1부터) |
| `card` | string \| null | `main`(메인이벤트) \| `co-main` \| `prelim` \| `undercard` \| `null`(구분 미확인) |
| `weightClass` | string | 체급 (예: `페더급`, `-66kg 계약체중`, `플라이급 타이틀전`) |
| `red` | object | `{ "name", "result" }` — 레드 코너. `result`는 `win` \| `loss` \| `null` |
| `blue` | object | `{ "name", "result" }` — 블루 코너 |
| `method` | string \| null | 승부 방식 (`KO`, `TKO (펀치)`, `리어네이키드 초크` 등) |
| `round` | number \| null | 종료 라운드 |
| `time` | string \| null | 해당 라운드 종료 시각 (`"2:24"`) |

### `status` 값

| 값 | 의미 |
| --- | --- |
| `scheduled` | 예정 |
| `live` | 진행 중 |
| `finished` | 종료 |
| `postponed` | 순연 |
| `canceled` | 취소 |

## 현재 데이터 요약 (2026-12-27 09:40 KST 기준)

| 종목 | 파일 | 경기·대회 수 | 12/27 경기 수 | 비고 |
| --- | --- | ---: | ---: | --- |
| 축구 | `data/soccer.json` | 0 | 0 | 비시즌. 2026 시즌 종료, 2027 일정 미발표 |
| 야구 | `data/baseball.json` | 5 | 0 | 비시즌. KBO 2027 개막전 5경기(2027-03-20)만 수록 |
| 농구 | `data/basketball.json` | 13 | 4 | KBL 8경기(종료 2·예정 6), WKBL 5경기(종료 2·예정 3) |
| 배구 | `data/volleyball.json` | 8 | 2 | V-리그 남자부 4·여자부 4 (종료 2·예정 6) |
| MMA | `data/mma.json` | 4 | 0 | ROAD FC 종료 1, UFC 예정 3 (2027-01-17·24·31) |
| **합계** | `data/all.json` | **30** | **6** | |

종목별 파일의 `notes`와 `unannouncedTimes`(MMA)에 제외·미확정 항목을 적어 두었습니다.

## 네이버 스포츠 경기 API 목록 (`data/naver-game-apis.json`)

네이버 스포츠 '오늘의 경기'(일정/결과) 목록에 뜨는 경기의 `gameId`와, 그 `gameId`의 상세 데이터가 있는
네이버 스포츠 비공식 내부 API 주소를 **2026-12-28 ~ 2027-01-03(7일, KST) 전체 종목**에 대해 모은 파일입니다.
(기준 시각은 파일의 `updatedAt`)

- Raw: https://raw.githubusercontent.com/spohub/json/main/data/naver-game-apis.json
- 목록 건수: **216건** (중복 `gameId` 없음)
  - 날짜별: 12-28 28 · 12-29 17 · 12-30 35 · 12-31 30 · 01-01 24 · 01-02 35 · 01-03 47
  - 종목별: 축구 104 · 농구 79 · 배구 19 · 일반 8 · 야구 6 (골프·e스포츠는 이번 주간 0건, 사유는 `notes`)
- 경기 상세 API: `https://api-gw.sports.naver.com/schedule/games/{gameId}` (`apiTemplate`)
- 네이버 스포츠 경기 페이지: `https://m.sports.naver.com/game/{gameId}` (`webUrlTemplate`)

### `data/naver-game-apis.json` 주요 필드

| 필드 | 설명 |
| --- | --- |
| `schemaVersion` / `updatedAt` / `timezone` | 기존 파일과 동일 (`1.0.0`, ISO 8601 `+09:00`, `Asia/Seoul`) |
| `dateRange` | `{ "start": "2026-12-28", "end": "2027-01-03", "days": 7 }` |
| `apiTemplate` / `webUrlTemplate` | 경기 상세 API·경기 페이지 주소 템플릿 (`{gameId}` 치환) |
| `listEndpoint` | 목록을 받아온 네이버 '오늘의 경기' API (`.../schedule/today-games?date=YYYY-MM-DD`) |
| `source` | `NAVER Sports (unofficial internal API)` |
| `notes` | 수집 방식·CORS/헤더 제약·비시즌/0건 종목 등 참고 메모 (string[]) |
| `verification` | 수집·검증 결과 (종목별 교차 확인 건수, 상세 API 표본 응답, CORS 결과 등) |
| `summary` | 전체/날짜별/종목별/카테고리별 건수와 상태 분포 |
| `games` | 경기 배열 (날짜 → 경기 시각 → 종목 순) |

**`games[]` 항목**

| 필드 | 설명 |
| --- | --- |
| `gameId` | 네이버 스포츠 경기 ID (대소문자 구분) |
| `apiUrl` | `https://api-gw.sports.naver.com/schedule/games/{gameId}` |
| `webUrl` | `https://m.sports.naver.com/game/{gameId}` |
| `date` / `startTime` | 경기 날짜(`YYYY-MM-DD`) / 시작 시각 ISO 8601 `+09:00` |
| `sport` / `sportLabel` | 네이버 superCategoryId (`football`·`baseball`·`basketball`·`volleyball`·`general`) / 한글 라벨 |
| `upperCategoryId` / `upperCategoryLabel` | 국내·해외 구분 (`kfootball`·`wfootball`·`kbaseball`·`wbaseball`·`kbasketball`·`wbasketball`·`kvolleyball`·`others`) / 한글 라벨 |
| `categoryId` / `league` | 리그 코드 (`epl`·`nba`·`kbl` 등) / 리그명 |
| `kind` | `match`(홈·원정 팀이 있는 경기, 185건) · `relay`(자체 중계 프로그램, 25건, `relayUrl` 포함) · `event`(일반 이벤트, 6건) |
| `title` | 경기명 (`홈 vs 원정` 또는 네이버 제목) |
| `home` / `away` | `{ name, code, score, emblemUrl }` — `kind`가 `match`가 아니면 `null` |
| `winner` | `HOME`·`AWAY`·`DRAW`, 종료된 `match`에만 값(아니면 `null`) |
| `status` / `statusNormalized` | 네이버 원시 코드(`BEFORE`·`STARTED`·`RESULT`) / 정규화(`scheduled`·`live`·`finished`·`postponed`·`suspended`·`canceled`) |
| `statusLabel` / `statusNum` | 네이버 `statusInfo`(예: `경기종료`, `3쿼터`) / `statusNum` |
| `cancel`·`suspended`·`postponed`·`reversedHomeAway`·`timeTbd` | 네이버 원시 플래그 |
| `stadium` / `round` / `roundCode` | 경기장 / 라운드 표시(예: `16`, `3R`) / 라운드 코드(예: `nba_r`) |

> ⚠️ **브라우저에서 직접 호출은 막힙니다.** 네이버 스포츠 API는 `Origin` 헤더를 검사해, 다른 도메인의
> 웹 페이지에서 `fetch`로 부르면 **HTTP 403**을 돌려줍니다(`Origin: https://m.sports.naver.com`은 200 +
> `Access-Control-Allow-Origin`). 서버(프록시)에서 호출하거나 브라우저라면 자체 백엔드를 거쳐야 합니다.
> 서버에서 부를 때도 `Accept-Encoding: gzip, deflate, br` 등 브라우저 유사 헤더가 없으면 응답 없이
> 타임아웃됐습니다. 자세한 내용은 파일의 `notes`·`verification`을 참고하세요.

## 수집 기준과 주의사항

- **비공식 저장소입니다.** KBO, KBL, WKBL, 한국배구연맹(KOVO), 한국프로축구연맹, UFC, ROAD FC 등
  공식 단체와 제휴하거나 공식 승인을 받은 API가 아닙니다. 상업적 이용 전에는 각 출처의 이용 약관을 확인하세요.
- **2026-12-27 09:40 KST에 웹에서 실제로 확인한 사실만** 담았습니다. 확인되지 않은 미래 경기,
  추측 스코어, 예상 라인업·순위는 넣지 않았습니다.
- 일정·중계 편성·시작 시각은 방송사·주최 측 사정으로 바뀔 수 있습니다. 중요한 일정은 `sourceUrl`의
  공식 페이지에서 다시 확인하세요.
- 경기 전 이벤트의 `score`는 `null`이고, 끝난 경기만 숫자가 들어갑니다. 진행 중(`live`) 경기·실시간
  스코어는 이 정적 데이터에 자동 반영되지 않습니다.
- **비시즌 종목**: 축구(2026 K리그 종료, 2027 K리그1 14개 팀·39라운드, 일정 미발표)와
  야구(2026 KBO 종료, 2027 개막전 2027-03-20 발표, 시범경기 미발표)는 `events`를 비우거나
  확인된 개막전만 수록하고 `seasonInfo`에 배경을 적었습니다.
- **중계 채널**: 확인된 경우에만 `broadcast`를 넣었습니다. 비어 있거나 필드가 없으면 미확인입니다.
- **MMA**: 시작 시각이 확인된 대회만 `events`에 넣었습니다. 날짜만 발표된 국내 대회는
  `unannouncedTimes`에 따로 적었습니다. 2027-01 UFC 대회는 한국 시간 기준 날짜(일요일 아침)로 표기했습니다.
- **갱신**: 현재는 수동 스냅샷입니다. 주기적 갱신 자동화는 별도로 구성할 예정입니다.
  데이터를 받아갈 때는 `updatedAt`을 확인해 오래된 데이터인지 판단하세요.

## 주요 출처

- KBL: https://www.kbl.or.kr/match/schedule · https://sports.daum.net/schedule/kbl
- WKBL: https://sports.daum.net/schedule/wkbl · https://wkbl.win/schedule · SPOTV 편성 안내
- V-리그: https://kovo.co.kr/games/v-leagues/schedules (KOVO 공식 일정·중계 편성표)
- KBO: https://koreabaseball.com/MediaNews/Notice/View.aspx?bdSe=12278 (2027 정규시즌 일정 발표) · 연합뉴스
- K리그: 연합뉴스 프로축구 결산 · 한국프로축구연맹 보도
- UFC: https://kr.ufc.com/events · 각 대회 페이지 (`kr.ufc.com/event/...`)
- ROAD FC: https://www.roadfc.co.kr/main/ · 스포츠조선·OSEN 현장 기사 · 므마(mmma.co.kr)
