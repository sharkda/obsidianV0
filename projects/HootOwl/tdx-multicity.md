# TDX: live parking for the rest of Taiwan — evaluation, plan and design

Up: [[INDEX]] · Roadmap: [[roadmap#F-02 — The next municipality, starting with 基隆]] · Feeds today: [[data-sources]]

**Status:** plan, not started. Written 2026-12-14, the day Taipei's JSON was found frozen ([[bugs]]). Nothing here ships in 1.0.

> [!info] For whoever picks this up, human or AI
> Read **The answer** and **Design** first. Every number under **What TDX actually returns** was measured on 2026-12-14 with Jim's own TDX key. Treat anything marked *unverified* as a question, not a fact.

## The question

Jim, 2026-12-14, quoting advice he had read:

> 「如果您的系統只服務「臺北市」且追求最高即時性、不想處理 Token 驗證，建議直接從臺北市資料大平臺抓取 XML 自行轉檔；若您的系統未來會擴展到「全台灣多縣市」，直接串接 TDX 平台會省去整合各縣市不同格式的時間。」

*Can we use TDX to get every other county's data later, and how?*

## The answer

**Yes, for new cities. No, as a replacement for the two we have.** And **never straight from the app**, only through our own server.

1. **TDX is the right source for city #3 onwards.** One schema, one login and WGS84 coordinates for every city that publishes. Every city we add by hand costs us its own quirks. New Taipei needed pagination past a firewall; Taipei changed format twice.
2. **Keep Taipei and New Taipei on their direct feeds:**
   - **New Taipei is not on TDX at all.** Zero off-street lots.
   - Taipei on TDX has **1,139 lots against 1,216** direct, and no charger status.
   - **TDX Taipei is a free second opinion.** If the direct feed freezes again, TDX would show it within minutes. See phase 3.
3. **The app must not call TDX itself.** Jim's key allows **5 requests per minute in total, shared by every user**. Two users would use it up. A small server has to poll TDX once and serve the result to everyone. That also keeps the TDX secret out of the app.

## What TDX actually returns — measured 2026-12-14

`GET https://tdx.transportdata.tw/api/basic/v1/Parking/OffStreet/ParkingAvailability/City/{City}?$format=JSON`

Bearer token from `POST https://tdx.transportdata.tw/auth/realms/TDXConnect/protocol/openid-connect/token` (`grant_type=client_credentials`). **Without a token every call is refused:** `401 Valid API Key Required`.

| City code | 中文 | Lots | With a live count | Source time |
|---|---|---|---|---|
| `Taipei` | 臺北市 | 1,139 | 1,118 | 19:05, live |
| `NewTaipei` | 新北市 | **0** | 0 | not published |
| `Keelung` | 基隆市 | 86 | 86 | live |
| `Taoyuan` | 桃園市 | 156 | 156 | live |
| `Taichung` | 臺中市 | 1,146 | 1,146 | live |
| `Tainan` | 臺南市 | 77 | 77 | live |
| `Kaohsiung` | 高雄市 | 731 | 701 | live |
| `YilanCounty` | 宜蘭縣 | 72 | 72 | live |
| `PingtungCounty` | 屏東縣 | 24 | 24 | live |
| `HualienCounty` | 花蓮縣 | 18 | 18 | live |
| `Hsinchu` · `HsinchuCounty` | 新竹市 · 新竹縣 | **0** | 0 | not published |
| `ChanghuaCounty` | 彰化縣 | **0** | 0 | not published |

Not sampled yet: 苗栗, 南投, 雲林, 嘉義市/縣, 臺東, 澎湖, 金門, 連江. **Several cities publish nothing**, so "all of Taiwan" really means about ten cities.

**Shape of one live record** (Taichung):

```json
{"CarParkID": "01P0C0001E", "CarParkName": {"Zh_tw": "中區-交通局-自由一期立體P(B1F-6F)"},
 "TotalSpaces": 470, "AvailableSpaces": 164,
 "Availabilities": [{"SpaceType": 1, "NumberOfSpaces": 290, "AvailableSpaces": 128},
                    {"SpaceType": 2, "NumberOfSpaces": 180, "AvailableSpaces": 36}],
 "ServiceStatus": 1, "FullStatus": 0, "ChargeStatus": 1,
 "DataCollectTime": "2026-12-14T19:03:02+08:00"}
```

Each response also carries `SrcUpdateTime` and `UpdateInterval`.

**Static lots:** `…/v1/Parking/OffStreet/CarPark/City/{City}` gives name, address, fare text, and **`CarParkPosition` already in WGS84**, so there is no TWD97 conversion as Taipei needs. `UpdateInterval` 14400, i.e. 4 hours.

**IDs:** TDX Taipei uses the same `TPE0080`-style IDs as the direct feed, so the two can be compared lot by lot. On 2026-12-14 at 19:04, TDX said TPE0080 = 6 and TPE0835 = 8.

**Rate limit:** headers `x-ratelimit-limit-minute: 5`. The sixth call within a minute gets `429 API rate limit exceeded` with `retry-after`. *Unverified:* whether a higher TDX membership tier raises this. Check the TDX member page before designing around 5.

## Design

```
TDX ──(1 key, ≤5 req/min)──▶ our poller ──▶ one JSON per city on a CDN ──▶ every app
                                (server)          (cached, public)
```

**Server side, the poller:**
- **Where:** the app already calls a cloud function for receipts (`ReceiptObs`). A scheduled function next to it is the cheapest home. *Unverified:* which platform and plan that is, and whether its scheduler runs every 1–2 minutes.
- **Budget:** cities × (1 ÷ minutes between polls) must be ≤ 5 per minute, with the token refresh about once a day. For example, 5 cities every minute, or 10 cities every 2 minutes. Static lots once a day, one call per city, spread out.
- **Output:** per city, `{"src": SrcUpdateTime, "lots": [[id, available], …]}`. That's small, already the shape the app wants, and gzipped by the CDN.
- **The secret lives only here.** See the warning below.

**App side:**
- **One generic `TdxCityObs: Mu1Base`, parameterised by city code,** instead of one hand-written class per city like `TaipeiObs` and `NewTaipeiCityObs`.
  - Daily: the static CarPark feed, from our CDN.
  - Minutely: our per-city JSON.
- **Freshness comes free:** the feed's `src` time goes into `MncplParkAvPack.published`, which the 2026-12-14 freshness cap already reads (`Municipal.feedCapped`).
- **What each new city still needs from us, as [[roadmap#F-02 — The next municipality, starting with 基隆|F-02]] lists:**
  - its fence (E-12)
  - the onboarding city list (E-24)
  - `destinationChoices`
  - the App Store copy
  - the TDX licence credit next to the city's own

## Plan

| Phase | What | Why then |
|---|---|---|
| **0 · before 1.0** | Nothing new. Decide what to do about the TDX secret already in the app (warning below). | 1.0 is Taipei + New Taipei, both direct |
| **1 · Keelung (F-02)** | Poller with one city, plus `TdxCityObs`. Keelung has 86 live lots on TDX. | Keelung is the decided next zone ([[data-sources]]); one city proves the pipeline |
| **2 · More cities** | Add cities from the table by demand: Taoyuan and Taichung are the big ones | Each is then mostly a fence plus copy |
| **3 · Cross-check Taipei** | The poller also fetches TDX Taipei and alerts when it disagrees with the direct feed for an hour | Would have caught the 2026-10 freeze in about an hour instead of eight weeks |

## Open questions

- [ ] **TDX licence and attribution wording**, and whether redistributing through our CDN is allowed. Read the TDX terms before phase 1.
- [ ] **Membership tier and its rate limits.** Is 5 per minute the free tier?
- [ ] **Poller platform and cost** (see Design).
- [ ] The cities not yet sampled.

> [!warning] The TDX client secret is already inside the shipping app
> `hootowl/network/Tdx.swift` holds `clientId` and the client secret in source, so they are in every build and readable from the binary. TDX is only used by developer screens today (`TdxView`, `ManualGears`). Anyone who extracts the secret can use up Jim's 5-per-minute quota.
> **Options:** remove the TDX code from the shipping target before 1.0, or rotate the secret when the server takes it over in phase 1. The repo is private, so the source copy is a smaller worry.

## Related

[[data-sources]] · [[data-schema-lifecycle]] · [[roadmap]] · [[bugs]] · [[decisions]]

---

## 2026-12-24 — TDX proxy on Cloudflare Workers

> [!info] Added 2026-12-24, at Jim's request. Everything above this line is unchanged from 12-14. Where the two disagree, see **Conflicts with the 12-14 notes, to settle** at the end of this section.

### Decided (Jim, 2026-12-24)
- **Cloudflare Workers** (not CloudFront) sits between the app and TDX.
- **The TDX key never goes in the app.** The Worker gets the TDX token itself.
- **Why:** so the TDX key can't leak out with the app. Anything in the app binary can be extracted.

### Still open
- **Hsinchu data source:** TDX or Hsinchu City's own open data.
- **Cache times:** how long the Worker caches the token and the availability data.
- **Rate limit:** for app → Worker, and how the Worker spreads TDX's 5 per minute.

### Proposal (not decided, still being evaluated)
1. Flow: HootOwl app → Worker → TDX API.
2. Client ID and secret stored with `wrangler secret put`, never in git.
3. Worker exchanges them for a token via OAuth2 client_credentials, caches it, and refreshes shortly before it expires.
4. Short Worker-side cache of parking data, shared by all users, to save quota.
5. Only the paths the app needs are open: no open proxy. Plus a rate limit.
6. TDX 401 → refresh the token and retry once. TDX 429 or outage → serve the old cache with its data time.
7. Swift side: base URL points at the Worker; no TDX key left in the app.

### Next steps (Jim's "do these first")
1. Find the parking networking layer and models in the codebase.
2. Check TDX's official docs: token endpoint, Hsinchu parking API paths, update frequency, current quota. No assumptions from memory.
3. Check whether TDX's Hsinchu data has live free-space counts, and compare with Hsinchu City open data.
4. A short plan for Jim to confirm before any code.

### Measured 2026-12-24 (with Jim's key; no credentials in this note)
- **Token** endpoint as above: token valid `86400` s (24 h).
- **Quota headers:** `x-ratelimit-limit-minute: 5`, unchanged from 12-14.
- **新竹市 `Hsinchu`:** `CarPark` lists **24 lots** (static, last updated 2026-09-10, `UpdateInterval` 14400). `ParkingAvailability` returns **0 records** (`UpdateInterval: -1`). **No live counts on TDX.**
- **新竹縣 `HsinchuCounty`:** `CarPark` **39 lots**, `ParkingAvailability` **0 records**. Same picture.
- Same as 12-14, so this isn't a one-off outage.

### Conflicts with the 12-14 notes, to settle (asked Jim 2026-12-24)
1. **Which city first:** the decision of 2026-09-20 and roadmap F-02 say **Keelung (基隆) first**. The 12-24 brief says **Hsinchu (新竹) first**.
2. **Proxy vs poller:** the 12-14 design is a **scheduled poller** that publishes one JSON per city to a CDN, so user traffic never reaches TDX. The 12-24 proposal is a **request-driven proxy** with a short cache.
3. **Hsinchu via TDX:** TDX has no live Hsinchu data (above). Unless that changes, Hsinchu means Hsinchu City's own feed.
4. **Platform:** the 12-14 note left this open ("next to the receipts cloud function", which is in fact dead config). Cloudflare Workers settles it. Noted here, not a real conflict.
5. **The secret already in the app:** still in `Tdx.swift` and in build 7. The 12-24 decision means it should be rotated once the Worker holds it, or removed from the target.

### Measured 2026-12-24, 20:54 — Hsinchu City's own feed (新竹市 open data)
- **Dataset:** data.gov.tw `129136` 「新竹市剩餘停車位資訊」, licence 政府資料開放授權條款－第1版. Its listed frequency says "every year", which is wrong: the data is live.
- **The URL on data.gov.tw is stale:** `https://hispark.hccg.gov.tw/OpenData/GetParkInfo` now 301s to a web page. **The working URL:** `https://hisparkweb.hccg.gov.tw/OpenData/GetParkInfo`, plain JSON, **no key**.
- **53 records, 49 with car spaces.** 50 of 53 updated within 5 minutes of the fetch; 3 were stale (2 from the afternoon, 1 from 12-23).
- **Fields:** `PARKNO`, `PARKINGNAME`, `ADDRESS`, `BUSINESSHOURS`, fares in `WEEKDAYS` / `HOLIDAY`, `FREEQUANTITY` / `TOTALQUANTITY` (car), plus motorbike `…MOT`, disabled `…DIS`, **EV `…ECAR`**, `…FDY`, `…BIG`, `…CW`. `LONGITUDE` / `LATITUDE` in **WGS84** and a per-lot `UPDATETIME`.
- **Static info and availability come in one file**, unlike TDX's two calls.
- **vs TDX:** TDX lists 24 Hsinchu lots and **no live counts**. Hsinchu's own feed has 53 lots, live, with EV counts. **Hsinchu's own feed is clearly better.**
- **Not checked:** 新竹縣's own feed, and how often `UPDATETIME` really moves (one sample only).
- **TDX quota docs:** TDX's sample-code README says the per-key limit depends on the subscription plan (since 2024-04-29), and the token endpoint allows 20 calls per minute per IP. The plan table itself is **unverified**. Our key's measured limit is 5 per minute.

### 2026-12-26 — Jim: live counts are required → Hsinchu City uses its own feed; Hsinchu County checked
- **Decided (Jim, 2026-12-26):** live free-space counts are a must. TDX has none for Hsinchu, so **新竹市 = the city's own feed** (`hisparkweb.hccg.gov.tw/OpenData/GetParkInfo`, above).
- **新竹縣 has no live source found.**
  - TDX `HsinchuCounty`: 39 lots, `ParkingAvailability` 0 records (measured 12-24).
  - The county's own open data, data.gov.tw `109313` 「新竹縣路外停車場」 (file on `ws.hsinchu.gov.tw`): **143 lots, static only**. Fields: operator, phone, name, 行政區, address *as land-lot numbers*, type, space count as text ("小型車167格"), fee type. **No coordinates, no free-space count**, irregular updates.
  - A web search for a county live-availability dataset found nothing.
  - So the county could only be shown as a static map with no counts, and even that needs geocoding from land-lot numbers.
- **Options for the county (not decided):** (a) skip it and say "no live data" in the coverage notice; (b) ask 新竹縣政府交通旅遊處 whether a live API exists (竹北 lots are often run by private operators with their own systems); (c) static-only pins later.
