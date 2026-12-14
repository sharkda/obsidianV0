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
