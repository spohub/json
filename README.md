# spohub/json — 스포츠 일정·스코어 JSON (MMA 스냅샷 + 실시간 API 안내)

한국 국내 위주 5개 종목(**축구 · 야구 · 농구 · 배구 · MMA**)의 일정·스코어 API입니다.
실시간 일정·스코어는 **Cloudflare Worker** `spohub-sports-api`가 Cloudflare KV에 갱신해 두고 내려주며,
이 저장소에는 **매일 갱신되는 MMA 데이터(`data/mma.json`)** 와 메타데이터(`index.json`)만 둡니다.

- 시간대: 모든 시각은 `Asia/Seoul` 기준 ISO 8601(`+09:00`)
- 기준 시각(MMA): **2026-12-27 09:40 KST** (`data/mma.json`의 `updatedAt`)

## 실시간 API (권장)

- Base URL: **https://spohub-sports-api.spohub.workers.dev**
- 모든 응답에 `Access-Control-Allow-Origin: *` → 데스크탑 웹·모바일 앱에서 바로 `fetch` 가능
- 갱신: 1분 크론 + 스마트 게이팅(live 경기 또는 경기 시작 -4시간 ~ +15분인 경기가 있을 때만 네이버 스포츠를 호출해 변경 시에만 KV에 저장), 6시간마다(03:00·09:00·15:00·21:00 KST) 오늘~+6일 7일치 일정 갱신
- `?pretty=1` 을 붙이면 들여쓰기된 JSON을 돌려줍니다.

| 메서드 | 경로 | 내용 | Raw URL |
| --- | --- | --- | --- |
| GET | `/health` | 상태, 1분 게이팅(`activeWindow`), 마지막 갱신 시각, 경기 수, 엔드포인트 목록 | https://spohub-sports-api.spohub.workers.dev/health |
| GET | `/api/schedule` | 7일치 표준 스키마 일정·스코어. 쿼리: `date=YYYY-MM-DD`, `sport`, `kind`, `status` | https://spohub-sports-api.spohub.workers.dev/api/schedule |
| GET | `/api/today` | 오늘(KST) 경기 목록 + 최신 스코어·상태. 쿼리: `sport`, `kind`, `status` | https://spohub-sports-api.spohub.workers.dev/api/today |
| GET | `/api/live` | 현재 `status=live` 인 경기만. 쿼리: `sport`, `date`, `kind` | https://spohub-sports-api.spohub.workers.dev/api/live |
| GET | `/api/games/:gameId` | 단일 경기(MMA 대회 `id` 포함). `?detail=1` 이면 네이버 상세 API 실시간 조회 | https://spohub-sports-api.spohub.workers.dev/api/games/:gameId |
| GET | `/api/mma` | MMA 대회·대진·결과 문서(`data/mma.json`과 같은 내용 + `summary`). 쿼리: `status`, `league` | https://spohub-sports-api.spohub.workers.dev/api/mma |

- `sport` 값: `soccer` · `baseball` · `basketball` · `volleyball` · `mma` · `others`
- `kind` 값: `match`(홈·원정 경기) · `relay`(자체 중계) · `event`(일반 이벤트)
- `status` 값: `scheduled` · `live` · `finished` · `postponed` · `suspended` · `canceled`
- `GET /api/schedule?sport=mma` 는 7일 윈도우 밖의 MMA 대회(1/17·1/24·1/31 UFC 등)까지 모두 반환합니다.

```js
const res = await fetch('https://spohub-sports-api.spohub.workers.dev/api/today');
const data = await res.json();
const live = data.games.filter(g => g.status === 'live');
```

## 이 저장소에 남은 파일

```
index.json        메타데이터 + 실시간 API(liveApi) 안내 + data/mma.json 링크
data/mma.json     MMA 대회 일정·대진·결과 (매일 10:00 KST 갱신, KV schedule:mma와 같은 내용)
README.md
```

### `data/mma.json`

- Raw: https://raw.githubusercontent.com/spohub/json/main/data/mma.json
- 기준 시각: **2026-12-27 09:40 KST** (`updatedAt`)
- 대회 **4건** (`events`) + 시각 미정 **5건** (`unannouncedTimes`) + `notes` + `sources`
  - ROAD FC FIGHT X-MAS(2026-12-26, 종료·결과 4경기)
  - UFC Fight Night: Rodriguez vs. Garcia(2027-01-17, 13경기) · UFC Fight Night: Brady vs. Bonfim(2027-01-24, 12경기) · UFC 336: Van vs. Kape(2027-01-31, 9경기)
- MMA 일정·결과 갱신은 매일 10:00 KST에 확인하며, 내용이 바뀔 때만 `data/mma.json`과 Cloudflare KV `schedule:mma`를 함께 갱신합니다. 대회 당일에 진행 중이면 30분 단위로 결과를 갱신합니다.
- 실시간 조회는 `GET /api/mma` 또는 `GET /api/schedule?sport=mma` 를 쓰면 되고, 같은 내용을 `summary`(총 대회·총 바우트·상태별 건수)와 함께 돌려줍니다.

**`events[]` 주요 필드**

| 필드 | 설명 |
| --- | --- |
| `id` | 고유 ID (예: `ufc-336-2027-01-31-van-kape`) |
| `sport` / `league` | `mma` / 단체명 (`ROAD FC`, `UFC`) |
| `eventName` | 대회명 |
| `startTime` | 대회 시작 시각 (ISO 8601 `+09:00`, 첫 경기 기준) |
| `status` / `statusDetail` | `scheduled` · `finished` 등 / 상태 상세 |
| `venue` / `broadcast` | 개최지 / 중계 채널·플랫폼 (`string[]`) |
| `bouts` | 경기 배열: `order`, `card`, `weightClass`, `red`·`blue`(`{ name, result }`, `result`는 `win`·`loss`·`null`), `method`, `round`, `time` |
| `sourceUrl` | 출처 페이지 |

**`unannouncedTimes[]`**: 날짜·단체·대회명만 발표되고 시작 시각·대진이 확인되지 않은 대회 (`date`, `organization`, `eventName`, `venue`, `note`).

### `index.json`

- Raw: https://raw.githubusercontent.com/spohub/json/main/index.json
- `liveApi`(Base URL·엔드포인트 목록·갱신 방식)와 `files.mma`(`data/mma.json` URL·`updatedAt`·대회 수·시각 미정 수)를 담습니다.

## 정리 이력 (2026-12-28)

Cloudflare Worker `spohub-sports-api`로 전환한 뒤, 운영 중인 Worker가 읽지 않는 **12/27~12/28 정적 스냅샷 6개**를 저장소에서 삭제했습니다.

- 삭제: `data/naver-game-apis.json` (네이버 스포츠 7일치 216건 API 주소 스냅샷), `data/all.json`, `data/soccer.json`, `data/baseball.json`, `data/basketball.json`, `data/volleyball.json`
- 사유: 축구·야구·농구·배구는 Worker가 네이버 스포츠 `today-games`를 직접 호출해 KV에 자동 갱신하므로 정적 파일은 쓰이지 않습니다.
- 유지: `data/mma.json`(MMA는 네이버에서 긁지 않고 매일 갱신), `index.json`, `README.md`

## 주의사항

- **비공식입니다.** KBO, KBL, WKBL, 한국배구연맹(KOVO), 한국프로축구연맹, UFC, ROAD FC 등 공식 단체와 제휴하거나 승인을 받은 API가 아닙니다. 상업적 이용 전에는 각 출처의 이용 약관을 확인하세요.
- 일정·시각·중계 편성은 방송사·주최 측 사정으로 바뀔 수 있습니다. 중요한 일정은 `sourceUrl`의 공식 페이지에서 다시 확인하세요.
- 데이터를 받아갈 때는 각 응답의 `updatedAt`을 확인해 기준 시각을 판단하세요.
