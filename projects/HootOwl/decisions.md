# HootOwl — Decisions

Architectural and design decisions, with brief rationale. Newest at top.

---

## 2026-12-25 — Ratings: ask engaged users at good moments, not paid users only

**Decision (Jim, taking Claude's recommendation):** in 1.1, use Apple's built-in rating prompt, triggered right after subscribing or starting the trial, or after use on several separate days with a pinned car park. A Settings "rate this app" row is shown to everyone. **Why not paid users only (Jim's first idea):** subscribers are a few percent, and the 2-month trial means almost no one has paid in the first months, so the listing would sit without ratings. iOS caps the prompt at 3 times a year anyway, so timing matters more than audience. **Guideline limits:** choosing whom to ask is fine; rewarding a rating, or filtering with our own "do you like it?" pre-prompt, is not. → [[release-plan]] F-03

## 2026-12-24 — TDX goes through a Cloudflare Worker; the key never ships in the app

**Decision (Jim):** Cloudflare Workers is the proxy between the app and TDX; the Worker gets the token, and no TDX key is in the app. **Why:** a key in the app leaks with every copy of it. Cache times, rate limit and Hsinchu's source are still open; the proposed design is in [[tdx-multicity#2026-12-24 — TDX proxy on Cloudflare Workers]].

## 2026-12-24 — App privacy manifest: NSPrivacyTracking false, no tracking domains
- The app target's manifest covers our own code only; AdMob's bundled manifest declares its tracking (Device ID). ATT prompt and the ASC privacy answers (Device ID + Advertising Data = tracking) are unchanged.
- Never list Google's ad domains in `NSPrivacyTrackingDomains`: iOS blocks them when ATT is declined, so ads would stop for most users.
- Rationale lives in `hootowl/PrivacyInfo.README.md`, not as plist comments.

## 2026-12-24 — English stays the primary language for 1.0

**Decision (Jim):** keep English (U.S.) as the App Store primary language; retry 繁體中文 after 1.0 is approved. **Why:** ASC refused the switch ("required screenshots for each version in this language") although the zh-Hant set filled the Required iPhone slot, and the cause wasn't found. **Cost is small:** users whose device is in Chinese get the zh-Hant page regardless; primary only decides the fallback for untranslated territories (Japan, Vietnam, Malaysia), where English is arguably the better fallback anyway.

## 2026-12-23 — Subscription: return after purchase; Xcode runs the ASC-synced StoreKit file

**Return after purchase:** a completed purchase sends the user back to where they opened the subscription page from, through a dedicated `purchaseSettledRelay`. **Why not the tier relay:** it also fires at launch and on restore, and those must never move the user. Apple's own "You're all set" sheet is the confirmation, so nothing is lost by leaving.
**StoreKit config:** the scheme uses `hootowl.storekit`, the file Jim syncs from App Store Connect (Taiwan storefront). One file only; `storekit2026.storekit` was deleted. **Why:** two files let the simulator show a price ASC no longer had.
**Subscription as set in ASC by Jim:** monthly, NT$30, 2-month free trial. **Tax categories:** Apple's defaults (App Store software; subscription matches the app).

## 2026-12-14 — A feed's own timestamp can veto "fresh"; more cities come through TDX via a server

**Freshness:** a successful download no longer proves data is current. When the feed's own publish time is older than 30 minutes, it wins (`Municipal.feedCapped`). Only past 30 minutes, because the feed time always trails our clock by a few minutes, and capping every time would flicker healthy cells. **Why:** Taipei's JSON downloaded fine for eight weeks after it froze ([[bugs]]).
**More cities (Jim asked):** TDX for city #3 onwards. Taipei and New Taipei stay direct, because New Taipei isn't on TDX and Taipei direct has more lots. Never call TDX from the app: the key allows 5 requests per minute across all users. Plan and measurements in [[tdx-multicity]]. Not started.

## 2026-11-12 — On the map, the user's zoom wins; fit to nearby lots only once

**Decision (Jim asked: *"can you keep the zoom factor?"*):** the map fits to the nearest lots once when it opens or when the user asks for "back to me". After that, location updates only re-centre, at the camera height on screen. A user who has pinched keeps their zoom and never gets an automatic fit.
**Why:** re-fitting on every update pulsed the map on a moving car, and the code's own rule (`userHasSetSpan`: "their zoom is theirs from now on") was not being honoured by the fit. **Rejected:** following at the reported span (a runaway zoom-out, see [[bugs]]).

## 2026-11-06 — StoreKit 2 verification outranks the legacy receipt check

**Decision:** a subscription that `Transaction.currentEntitlements` verifies is never revoked by the `verifyReceipt` cloud-function check. **Why:** StoreKit 2 already verifies on device; the old check can only fail open-the-ads on paying users (missing receipt, network, a deprecated endpoint). **Reopen:** when 1.1 removes the receipt path entirely.

## 2026-11-06 — App Store media: 繁體中文 only, Jim records the preview himself

**Decision (Jim):** the screenshots and App Preview are Chinese for both store languages, uploaded to the primary language. Jim records on the iPhone 18 Pro Max simulator (Release, zh-Hant) and edits in iMovie's App Preview project (886×1920, 15–30 s). Tools: `~/Movies/HootOwl-preview/0-prepare … 4-stop.command` (reset, record, drive 台北車站 → 101).

---

## 2026-11-03 — Ship GM 1.0 with no third-party crash SDK (E-02)

**Decision (Jim):** *"yes, ship w/o 3rd party crash collect SDK, we can come back to this later with 1.1."* Closes **E-02**, the last open decision before the App Store Connect work.

**What ships instead:** **Xcode Organizer alone.** Apple collects crash reports from users who opted into sharing diagnostics, aggregates them, and shows them under Window → Organizer → Crashes. No SDK, no code change, nothing to declare.

**What that costs, stated honestly so nobody is surprised at launch.** Organizer is a *sample*, not a feed:

| | Organizer | A crash SDK (Crashlytics, Sentry) |
|---|---|---|
| Coverage | **only users who opted into sharing analytics** — a minority | everyone |
| Latency | **hours to a day** | minutes |
| Breadcrumbs | stack trace only | logs, user steps, custom keys |
| Non-fatals | ❌ none | ✅ caught errors, handled exceptions |

So at launch we will see *that* something crashed, roughly, eventually — not *why*, and not the quiet non-fatal errors at all.

**Why that is the right trade for GM 1.0 anyway, in the order the reasons actually weigh:**

1. **It would reopen R-09 days before submission.** A crash SDK collects **diagnostic data**, which is a declarable nutrition-label category. R-09's evidence is gathered and settled — precise location · app functionality · foreground-only · **never tracking**. Adding an SDK means re-deriving that table and re-answering the tracking question for a third-party collector, with a submission in the same week. The same argument kept feed-shape detection out of the binary in [[data-schema-lifecycle]].
2. **The crash class we knew about is already gone.** C1 (`9b957e6`) removed five `fatalError` sites and made both cities' feeds decode leniently. The thing most likely to crash the shipping app has been fixed, not merely instrumented.
3. **Launch-week volume is the lifetime minimum.** The sample Organizer gives is thinnest exactly when few users exist — but so is the blast radius, and 1.1 is already a commitment rather than a hope (J1, 2026-10-21).
4. **An SDK is a dependency, and this project has none.** No SPM packages at all today; AdMob is a manually embedded xcframework. Adding the first package manager dependency the week of submission is a build-system risk on top of a privacy one.

**The reopen trigger — what would make this wrong:** a crash in GM 1.0 that Organizer shows but cannot explain. If that happens, the answer is **1.1 with an SDK**, not guesswork. Revisit in the 1.1 planning pass either way: [[release-plan#1-1--the-first-update]].

---

## 2026-10-27 — Label the car parks with no live count (D-02)

**Decision (Jim):** *"show the label, this need to be done in 1.0."* Closes **D-02**, open since 2026-09-09, and **promotes it out of 1.1 into GM 1.0**.

**What made it a 1.0 item rather than a nicety — the numbers, measured against both live feeds the same day:**

| Feed | Lots | reporting `-9` | Share |
|---|---|---|---|
| 臺北市 | 1,214 | 96 | 7.9% |
| 新北市 | 1,378 | 957 | **69.4%** |
| **both** | **2,592** | **1,053** | **40.6%** |

**Four in ten car parks in this app have no live number.** It was never an edge case — it was the single most common thing the app has to say, and the one thing it never said. It also kills the standing assumption in [[data-sources]] that the rate would *"fall on its own as operators finish switching"*: thirteen months after the cause was identified, New Taipei is still at 69.4%. This is the steady state.

**What the user saw before.** Four surfaces, four different wordless tokens, none of them translated:

| Surface | Before |
|---|---|
| Map pin | a grey `P` |
| Lot detail sheet | `Available: -` |
| All tab row | `N/A` |
| Cyclops cell | `"-9, does not provide"` — **the raw feed sentinel, in a user-facing cell** |

**The distinction the fix exists to protect, and the reason it needed a type and not four string literals.** `cars < 0` and `cars == nil` are different facts. A negative value means the lot **is** in the feed and the source is declining to give a count — a fact about the car park, permanent until the city changes it. `nil` means *we* have nothing yet. Giving those the same words would have the app say *"this car park doesn't report live spaces"* on every cold launch, which is a lie. `AvailSignal` is the one place that reads the sign, so the four surfaces cannot drift apart again.

**What shipped (`7cebf96`, iOS Debug + Release clean, not yet run):**

| Surface | Now |
|---|---|
| Lot detail sheet | a sentence plus a second line explaining the dash the user is looking at |
| All tab | `No live` / 「無即時」 instead of `N/A`, filter chip with it |
| Cyclops | the sentinel replaced by the shared sentence |
| **Map pin** | **deliberately unchanged** — a ~12pt badge on a map that can hold hundreds has no room for words, and the explanation is one tap away in the sheet. Changing the glyph for 40% of pins is a visual risk with no gain |

**Copy, yours to overrule — it is three strings:**

| | en | 中文 |
|---|---|---|
| The sentence | *This car park doesn't report live spaces* | 本停車場未提供即時車位 |
| The second line | *The city's open data has no number for it. Total spaces are shown above.* | 市府開放資料沒有提供即時數字，上方顯示的是總車位數。 |
| The badge | *No live* | 無即時 |

**Two things found on the way, both left alone deliberately:**

- **There is already an unused string `"No live data from source"` / 「來源無即時資料」** in `Localizable.xcstrings`, translated, marked manual, wired to nothing. Someone drafted this exact copy before and never used it. Not reused, because *"source"* is our word, not a driver's — but it is there if you prefer it, and it is a one-line swap.
- **`Available` and `Total` shipped with no Chinese at all.** Both are now translated, because this work made them the labels a 中文 reader stares at while reading the note next to them. Part of what the 中文 pass would have had to find anyway.

**Not built:** Taipei's docs describe `-11` / `-12` / `-13` as fullness bands (`-11` 剩餘格位足夠, `-12` 不足半數, `-13` 不足) — real information the app discards. **Zero occurrences in either feed today**, so nothing was written for them. Noted in [[data-sources]] for the detector to watch.

**Impact:** `CoverageNoticeView.swift` (the new type and note), `NbsScreen.swift`, `MncplAllScreen.swift`, `MncplParkItemRowView.swift`, `CyclopsModel.swift`, `Localizable.xcstrings`. Bucket: [[release-plan]].

## 2026-10-27 — The subscription is "remove ads", and the app says exactly that

**Decision (Jim):** *"yes, you can change that to remove AD only, in the future, if we add subscriber only features we will get back to this."* This closes **D-01**, open since 2026-09-08.

**What was actually wrong.** `AppScreen.sorted()` returns the same tabs for every tier. The only thing a paid tier changes anywhere in the app is whether the ad banner renders. So the app was selling a tier whose gating had never been built — not a bug, a product question that could only be answered by the person who owns the product.

**Why this is the right answer and not a retreat.** There were two ways to make the sentence true: build gated features, or describe the product honestly. Building features days before a GM submission is how a release slips, and ad removal is a real thing people pay for — it is most of what a small utility's subscription is worth. The honest description costs nothing, needs no new code, and cannot be rejected for saying something the app does not do.

**What this means in GM 1.0:**

| | |
|---|---|
| Code | **No change.** The gating that exists is the gating we are selling |
| The purchase screen | Must say *removes the banner; every other part works exactly the same* — [[app-store-connect#what-each-claim-rests-on]] |
| App Store Connect | The subscription display name and description describe ad removal only, nothing broader |

**The condition on it, in Jim's words:** *"if in the future we add subscriber only features we will get back to this."* So this is not settled forever — it is settled for **as long as the only difference is the banner**. The trigger to reopen it is the first subscriber-only feature, and when that lands, **three things move together**: the gating, the purchase-screen copy, and the ASC subscription description. A new feature that quietly makes the copy false is the failure mode to avoid, and it is exactly the shape of **R-04** (a Store field that says something untrue about the app).

**Impact:** no files. Copy in [[app-store-connect]], bucket in [[release-plan#decisions-i-need-from-you-before-gm-10]].

## 2026-10-08 — 繁體中文 leads wherever both languages share a surface

**Decision (Jim):** *"since this is Taiwan Taipei focusing, in any pages where English and Chinese co-exist, please show the Chinese one instead... most chinese users will confused, and they are like 90%."* Applied to the support page the same day.

**The reasoning is a majority argument, and it is the right one.** A page that opens in English makes ~90% of its readers work out whether the page is even meant for them. That cost is paid by the many to serve the few, and the few in question — essentially one App Review reviewer — can be served another way.

**Which is what was done: ordering, not cutting.** English stays complete, below a rule, with a visible **English ↓** link at the top right. The things that protect the reviewer are cheap and all survive:

| Kept | Why |
|---|---|
| `Find Parking TW` in the `<h1>`, under 找車位 | The app name is **Latin script either way**, so it identifies the app above the fold in both languages. This was always the actual Guideline 1.5 requirement — *support for the app under review*, not *in English*. |
| A one-tap `English ↓` anchor | No JavaScript, no toggle, no interaction needed to discover it. |
| `lang="zh-Hant"` on `<html>`, `lang="en"` on the English section | Assistive tech and browser translation get the right language per region rather than one wrong guess for the page. |

**Scope — what this does *not* touch.** Checked before applying, so the rule does not get over-generalised:

- **The app's own `.xcstrings` are not co-existence.** They are per-device localisations; a user sees one language. Audited: the only strings mixing scripts are loanwords — `App`, `Apple`, `YouTube` inside Chinese sentences — which is correct Taiwanese usage and was left alone.
- **Per-localisation App Store Connect fields are not co-existence either.** Each locale is filled separately, so there is no ordering question.
- The two hardcoded `contactSubjectDefaultZh` / `contactBodyDefaultZh` literals are already Chinese-only.

So the rule bites on **web pages we publish**, which today means one page — and any landing page that follows.

## 2026-10-08 — app-ads.txt is hosted on our own GitHub Pages site

**Decision (Jim):** move `app-ads.txt` off Tappx's domain onto `https://sharkda.github.io/app-ads.txt`. Live, `text/plain`, `5845d7e` in `sharkda/sharkda.github.io`. The App Store **Marketing URL** becomes `https://sharkda.github.io` in both localisations.

**The prompt was a false alarm, and that is worth recording.** Jim could not reach `https://n90287707.app-ads-txt.com`. **Measured: it returns 200 with the correct content.** So the file was never down — what was unreachable was something on his side, most likely the Tappx dashboard. The move still stands on its own, but as **ownership, not repair**, and nothing was ever at risk.

**Why GitHub Pages is the right host, where almost nothing else is.** Crawlers read the developer website from the store listing and fetch `app-ads.txt` **at that domain's root**; a subdirectory is never read. That one rule eliminates the alternatives:

- **A user Pages site works because the repo is the domain root.** `sharkda.github.io` already existed and already served a file.
- **A project Pages site does not** — `sharkda.github.io/hootOwl/app-ads.txt` is a subdirectory.
- **The Wix site cannot** — it lives at `jimhsuyc.wixsite.com/tataro`, so the domain **root belongs to Wix**. `/app-ads.txt` there is 404 and not Jim's to change. **This is why the Tappx host existed in the first place**, and it is the constraint any future answer has to clear.

**The Tappx line was dropped, deliberately.** The old file authorised `tappx.com` as well as Google. There is no Tappx SDK, unit id or mediation anywhere in the app — the only linked ad framework is `GoogleMobileAds.xcframework`. **Authorising a seller you do not use is exactly what this file exists to prevent**, so carrying the line "just in case" would have inverted its purpose.

**The trap to remember: the file is per *domain*, not per app.** That is what makes it app-agnostic — one file covers every app pointing at this domain, so the next app needs no new hosting. **It also means the file must list every network used by *any* of those apps.** If a future app uses Tappx or any mediation partner, that line must come back or that app's inventory quietly stops selling. Silent failure, so it belongs on the release checklist.

**Verification is only partly possible now.** `curl` proves the file is reachable and correctly typed. Only the **AdMob console's app-ads.txt status** proves Google *found* it, and that cannot run until the app is live, because there is no listing to read the developer URL from yet.

**Left alone at the time, built later the same day:** the site's `index.html` was the single word `hello world` — the whole of the Pages repo's first commit — and it is what the product page's *Developer Website* link shows. It was offered rather than written unasked; Jim asked, and it is now a real home page. See the entry for that below. See [[app-store-connect#26-the-two-urls-that-are-not-per-app]].

## 2026-10-08 — The map pin and the Cyclops cell may disagree about colour

**Decision (Jim):** *"map pin and cyclops serves different purpose, their differences are acceptable."* **D-07 closed as accepted.** `06dc918` writes the reasoning next to `CustomButton.badgeColor` so it reads as a decision rather than drift.

**The state being accepted.** After `b907798` the two surfaces spend their channels differently:

| | Colour | Second channel |
|---|---|---|
| **Cyclops cell** | freshness | **size** → scarcity |
| **Map pin** | **scarcity** (maroon ≤3 / dodger >3) | **alpha** → age |

**Why this is right and not just tolerable.** The pin has no size channel to spend — it is ~12pt on a map that can hold hundreds of markers, and shrinking it further to encode scarcity would cost legibility before it bought information. More to the point, they are **different reading tasks**: you scan pins to decide *which one*, and you read a Cyclops cell to decide *how many, and can I trust it*. Freshness is a question you ask of a number you have already chosen to rely on; scarcity is the question that gets you there. Each surface put colour on the question its user is actually asking.

**The real risk was never user confusion — it was a future edit.** An inconsistency that looks accidental invites someone to unify it. Unifying in the obvious direction (one colour on the pin, alpha for age) would delete the at-a-glance "nearly full" signal that is most of what a pin does. So the decision is recorded **in the code**, at the property a reader would change, not only here.

**Alternatives considered:** make the pin match the cell — rejected above. Undo `b907798` so the cell matches the pin — rejected; that is the version that read as stale data. Add a legend — rejected by omission: a map that needs a key to read its own pins has already lost the glance.

See [[archive/sessions/2026-10-08/00-state-of-play|D-07]] and the sibling decision below.

## 2026-10-08 — On the Cyclops cell, colour means freshness and nothing else

**Decision (Jim):** every availability count renders in **one green** (`.fern`). `normalModeView`'s colour override is gone; **size** keeps carrying scarcity. `b907798`.

> *"the color of the cyclops changed, when the available seats is more than enough, that color is a bit like telling the data is out-dated, confusing… let's just make it simple, change them to green too. so there is no difference as long as the data is up-to-dated."*

**Jim was reading the screen correctly.** `CyclopsView.normalModeView` overrode `fontColor` to `.primaryM` for **10–19 spaces only** — alone among the ranges, with 0–9 and 20+ both left green. And `.primaryM` sits a shade from `.primary`, which is exactly what `AvailFreshness.heroColor` returns for **aging** data (`CyclopsModel.swift:68`). So two colours a shade apart were saying *"this lot has 10–19 spaces"* and *"this number is going stale"* — and **the second is the one a user has to be able to trust.** The screen was not merely ambiguous; it was spending its freshness channel on scarcity.

**What makes the fix clean rather than merely simpler.** The cell has two channels and now one meaning each:

| Channel | Means | Values |
|---|---|---|
| **Colour** | **freshness** | fresh → `.fern` · aging → `.primary` · stale → `.secondary` |
| **Size** | **scarcity** | ×1.2 under 10 · ×1.1 for 10–19 and 20–99 · ×1.0 for 100–999 · ×0.6 over 1000 |

Nothing was lost: size was already the stronger scarcity signal on that cell, and it covers the whole range rather than one band in the middle. The freshness overlay at `CyclopsView.swift:115` is untouched and is now unambiguous.

**Alternatives considered:** Jim's own first instinct was *"change it to blue or something"* — a third colour that still means up-to-date. Rejected by Jim mid-sentence, and he was right: any colour spent on scarcity re-opens the collision, because the reader has to know which channel a given hue belongs to before they can read either. A distinct hue would have been a *less confusable* collision, not an absent one.

**Verified:** iOS Debug/Release and macOS Debug/Release all build; a simulator run rebuilt the Cyclops cells twice with zero uncaught exceptions; `.primaryM` no longer appears in any scarcity path (only a `.tint` on `CyclopsScreen2`).

**Opened by this change — [[archive/sessions/2026-10-08/00-state-of-play|D-07]]:** the **map pins still encode scarcity in colour** (maroon ≤3 / dodger >3, `CustomButton.swift:34-38`) and age in **alpha**. So after today the two surfaces use colour for different things. Flagged for Jim, deliberately not resolved — the pin's constraint is real (a 12pt badge on a busy map has little room for a size channel) and it may be the right local answer even at the cost of cross-screen consistency.

## 2026-10-07 — Promotional text points at the city data

**Decision (Jim):** option **C** for the App Store promotional text, in both languages.

> *"I prefer C, straight forward and also finger point to city data!"*

**Why the reasoning holds.** C says what the app does in one clause with no setup, and it **attributes the numbers to the city governments** — which is the credibility claim this app genuinely has and most parking apps do not. It also pre-frames the likeliest complaint: a user who knows the counts come from the city reads a stale number as **the city's feed being quiet**, not as the app being wrong.

**My recommendation was different, and the disagreement is narrower than it looks.** I argued for the freshness-fading line, and against C on one ground: **"New:" is wasted on a launch where everything is new** — that framing is what this editable field is *for*, on the day a city is added. Neither quality Jim named depends on the word "New", so both forms are drafted and **the prefix is one phrase to drop**. The natural use of it is 「全新上線：基隆市」 when Keelung lands.

**The Chinese is not a translation of the English.** English says *"straight from city data"*; Chinese had room to name both governments outright — **「資料直接來自臺北市政府與新北市政府的開放資料平臺」** — at 70 of 170 characters. Spelling the pointer out costs nothing and is the entire point of the line. **臺** for the institutions, matching the app's own attribution string.

**Still true of this field:** it is the only listing text that changes **without a build**, so it is the cheapest thing on the page to get wrong.

## 2026-10-05 — The tab-restore pill stops mirroring the tab

**Decision (Jim):** *"stop mirroring the tab entirely."* The floating pill that brings back the auto-hidden tab bar now carries **one fixed symbol** — `chevron.up` — and `AppScreen.systemImageName`, the per-tab table it mirrored, is **deleted**. `7afc3fa`.

**Why mirroring failed, twice over:**

1. **It drifted.** Two of five tabs disagreed with their own pill. The map showed a **`tortoise`**, left over from the deleted `nbsCook0` screen. Subscribe showed **`cart.fill`**, against Jim's own 2026-09-08 choice of `creditcard.circle` — *"a card rather than a cart: this is a recurring charge, not a shop with items in it."* That decision reached `SubscribeAffordance.icon` and the tab label and **never reached the mirror table.**
2. **It was the wrong idea even when correct.** The map's tab icon is `location.fill`, which would have sat directly opposite the overlay's blue `location.circle.fill` — two location glyphs, one each side of the screen, doing different things. **A better table would not have fixed that.**

**The deeper half of the report, which a glyph swap would not have touched.** Jim read the pill as a second search button, and the reason is form rather than glyph: it is the **same size, same dark circle, same visual family** as the map's own overlay buttons. It said *"another one of those"* whatever was drawn on it. One distinct glyph that means "bring the bar back" answers that; a different tab icon would not have.

**Alternatives rejected:** fixing the two stale entries (keeps the sync burden and creates the map collision); fixing them and moving the overlay pair (most work, sync burden remains).

> [!note] The general lesson
> The table kept two things in sync that **did not need to be in sync.** The pill's job never changes, so neither should its icon. **Before deriving one value from another, ask whether it actually tracks it** — here it only looked like it did, and the obligation to maintain it went unmet twice.

## 2026-09-29 — `Municipal` and `NbsObsM` are main-actor isolated

**This closes E-10**, filed 2026-09-02 as *structural, not present*, which stopped being structural on 09-24 when the app aborted on every clean launch. That crash was patched at the boundary (`80a792a`); this is the part that remained — **making the rule the compiler's business rather than a convention held in comments.**

**Two annotations.** Both classes are `@Observable` state read by SwiftUI and mutated from Combine sinks fed by async work, and **neither had any isolation at all**. `DocDirFenceFolder` is `nonisolated` because it reads no instance state — it derives a path and creates a folder, and isolating it would drag callers onto the main actor for filesystem work that never touches `Municipal`.

> [!note] The measurement, and two wrong estimates on the way to it
> **First estimate: "3 sites."** Wrong — that build aborted early and never got deeper.
> **Second: "36 errors, a real refactor."** Also wrong, as a conclusion: nearly every one of those 36 was `NbsObsM` reaching into `Municipal` from outside the actor. **Annotating `NbsObsM` too — which it wanted anyway, being the other observable the map reads — took it to zero.**
>
> The lesson is not about actors. **A build that fails stops counting**, so an error total from a failed build is a lower bound and nothing more. Fix the first wave before quoting a number.

**Tried and reverted:** `nonisolated static let shared`. It does not compile — `init(repository:)` is itself isolated — and it was the wrong instinct regardless: silencing every `Municipal.shared` would have hidden exactly the call sites the annotation exists to surface.

**What it does and does not buy, today.** The project builds in **Swift 5 language mode**, where crossing isolation is a warning rather than an error. As it turns out there are **no remaining diagnostics at all**, so there is no Swift 6 to-do list left behind either — but the enforcement only becomes hard on a language-mode move, which is a separate and much larger job and is **not** being done before the release.

**Verified at runtime**, which matters more than compilation for a concurrency change: clean install, both cities' daily feeds land, cyclops rebuilds 3 of 3 across 3,162 lots, search runs, zero uncaught exceptions.

## 2026-09-24 — No ad banner on onboarding

**Decision (Jim):** suppress the AdMob banner while the onboarding tab is showing, rather than reflowing onboarding around it.

> *"onboarding top is clipped by Google AdBanner, either we can easily adapt it to the realstate, or if we can temporarily disable the ADBanner when in options/onboarding, I prefered we disable the ADBanner while in onboarding/option."*

**The mechanical reason:** the banner is a top `safeAreaInset`, so it pushes every screen down by its own height. Onboarding is one full-height page per tab, so it was the screen that lost its top.

**The product reason, which is the better one.** Onboarding is where the app explains itself — *including where the ad switch lives* (`onb_ads_note`, last page). **The one screen that talks about the ads should not be carrying one.** The user meets the explanation first and the banner immediately after, which reads as a deal rather than as a bait.

**Implementation note — `Interconnect` was the wrong object.** Jim suggested it, and it does coordinate screen state, but what it actually holds is **tab-bar visibility** and **`lastScreen`** — the screen you came *from*. Neither is "what is on screen now". `ContentView` already has `selection`, the live tab binding, which is exactly that.

**The environment value moves with it.** `\.adBannerHeight` follows the same condition, not just the banner view: screens pad themselves by it (`MncplCyclopsScreen` and friends), so leaving the old height in place while the banner is gone would hold the gap open.

**Verified both directions** — fresh install on onboarding builds no banner at all; with `screen_selection` on the map, `🪧 AdBannerView appeared` → `🟢 bannerViewDidReceiveAd`, with `NbsScreen` rendering and no tab switch logged.

**Revenue cost: near zero.** Onboarding is the default tab on a fresh install and effectively never revisited once the user switches away, so the suppressed impressions are the ones least likely to be worth anything.

**Also this session:** the onboarding settings disclosure is labelled **"Advanced configuration"** rather than "Options" — Jim's wording, and it sets the expectation that a normal user can skip it, which is the point of it being collapsed.

## 2026-09-24 — Onboarding stays a tab, and has two ways out

**Jim counted the exits** and asked whether they all do the same thing. Three of them did; one was an accident.

| Affordance | What it actually did |
|---|---|
| **Eject, top right** | `onboardExit()` — restores the toolbar, sends `onboardExitRelay(lastScreen)`. The designed exit |
| **Screen 3 "Enable Location"** | enables, then calls **the same `onExit`** |
| **Screen 3 "Not now"** | calls **the same `onExit`** |
| **Tab bar** | changes `selection` directly — same outcome, different path, the relay never fires |
| **"Back", top left** | **not an exit.** Chrome from two nested navigation containers |

**The ghost is gone.** `OnboardScreen` wrapped everything in a **deprecated `NavigationView`** — already on the backlog as such — whose only job was hosting the eject button in a toolbar. `LandingScreen` has its *own* `NavigationStack` for the views it pushes, so onboarding ran **two nested navigation containers**, and the outer one contributed a top-left button that exited nothing. Eject is a plain overlay now; the `NavigationView` went with it. `ea9ce8f`.

**Decision: onboarding stays a tab.** It is not a first-run gate — it is simply the **default value of the persisted `screen_selection`**, so a fresh install lands there and switching away once is permanent.

**Why keep it:** the screen explains coverage and pinning, and a user who wants that answer later has somewhere to go. A first-run cover would give exactly one exit, but nothing could ever bring it back.

**The cost, accepted:** while onboarding is a tab, **the tab bar is permanently a second way out.** No tidying removes that. Two is the floor.

**Alternatives rejected:** a `fullScreenCover` on first launch (one exit, but unrevisitable — *"what does the fading mean"* would have nowhere to be answered); cover-plus-tab (two ways in as well as two ways out, more moving parts than the problem).

## 2026-09-23 — Destination mode ships in build 1

**Decision (Jim):** merge `destination-mode` into `main` and ship it in the first release rather than as a later update.

> *"i want destination mode in build 1, we need to let our potentional users test the app before they are in the zone."*

**Why that framing matters.** The obvious argument for shipping it was App Review — a reviewer in California is a guaranteed out-of-zone user, and destination mode makes the app demonstrate itself without them reading the notes. **Jim's reason is the product one:** someone planning a trip to Taipei should be able to decide the app will work for them *before they arrive*. The reviewer benefiting is a side effect, not the point.

**Alternative rejected: ship build 1 without it, add it later informed by real usage.** Defensible — it would have told us whether anyone outside Taipei installs at all before betting a release on a hypothesised segment. Rejected because the segment is not really hypothetical: a Taiwanese commuter app has users abroad, and the first release is exactly when a potential user is deciding whether to keep it.

**Correcting something I had said:** I claimed R-01 (archive) and R-20 (review notes) were "waiting behind" this decision. **They were not.** `main` was releasable from 09-19, and R-20 is text pasted into App Store Connect with no relationship to any code. The only real question was sequencing — whether the merge precedes the archive — and build numbers are a counter, not a statement.

**Merged as a fast-forward, twelve commits, verified on `main`:** all four configurations build, and a clean out-of-zone first install reaches the picker with the three landmark default pins seeding properly.

## 2026-09-22 — The destination picker offers one button, not one per fence

**Decision (Jim):** the out-of-coverage picker offers a single **"Go to Taipei"**, dropping at Taipei Main Station — not one button per covered city.

> *"the two city are too close and one is surrounded by the other, there is no point to provide two buttons now."*

**Why.** New Taipei City surrounds Taipei City, so wherever you land you can pan into the other in a second. The second button asked the user to make a decision **on the screen where they know least about the app**, between two options that differ by a second of panning.

**The structural consequence.** `destinationChoices` stops deriving from the loaded fences. **Fences are a *data* boundary; this is a *destination offer*** — and the two stop agreeing the moment one metro is served by several fences, which is already true here. New metros get added by hand.

**Revisit when:** a genuinely separate metro is covered. **Keelung** is the named next zone and is far enough out to earn its own button; another Taipei-adjacent district would not be.

## 2026-09-20 — Keelung is the next zone, and a bug is the reason we know

**Decision (Jim):** when a third municipality is added, **Keelung (基隆市) goes first.**

**How it came up.** Building the service-area test, Keelung turned out to be a **false positive**: it tests as *inside* the New Taipei fence, because these fences are convex hulls of each city's car parks and the New Taipei hull bulges out over Keelung. The app would show a green "search here" button and promise live parking it does not have.

**Jim's read turned that from a defect into a roadmap item:** *"it's worth noting that Keelung should be the next zone we should cover if not yet."* The geometry is telling us something real — Keelung sits inside the commuter belt this app already serves, close enough that its car parks fall within the hull of its neighbour's. **The people already using this app drive there.**

**What it means practically:**
- The false positive is **shipped deliberately** for now. Soft failure: a search finds nothing rather than something wrong.
- Adding Keelung **fixes the bug as a side effect** — the area stops being a false promise and becomes real coverage.
- Until then, `onb_s1_body` and the subtitle stay as they are.

**Not chosen, and why it would have been the wrong fix:** tightening the boundary to exclude Keelung. That treats a demand signal as a rendering error.

## 2026-09-20 — The vault lives at `~/obsidianV0` on every machine

**Decision (Jim):** rather than make the documentation path-agnostic about where the vault is, **put the vault at the same absolute path on every Mac.** Jim is moving the Air's copy to `~/obsidianV0` to match.

**Why it is the better call.** `CLAUDE.md` is committed to the app repo and contains `Vault path: ~/obsidianV0`. That line either matches reality or the session-start protocol silently reads nothing — and it is the *first* thing that runs, before anyone can notice something is wrong. **A convention enforced once beats a discovery routine that has to work every time.** It also means `.claude/settings.local.json`, which is gitignored and therefore per-machine, can be copied across **verbatim** instead of being rewritten with new paths.

**Alternatives rejected:**
- **Make `CLAUDE.md` path-agnostic.** Considered first, and it is the wrong shape: something has to resolve the path eventually, and doing it at session start on every machine is more moving parts than putting one folder in one place.
- **Per-machine `CLAUDE.md`.** It is in git; divergent copies would conflict on every pull.
- **Discovery by marker file.** Written and tested (finding the vault from `projects/HootOwl/INDEX.md`), and kept in [[working-agreements]] as a **fallback** — useful if a machine ever differs, not the primary mechanism.

**Still differs per machine, deliberately:** the **app repo's** location. Nothing depends on it being in a fixed place, because every command is written to run from `git rev-parse --show-toplevel`.

## 2026-09-19 — A reviewer in California tests the app through the address search, not a feature we build

**Decision:** the App Review Notes lead with *"open the first tab, type `Taipei 101` in the search bar"*. **No code was written for review purposes.**

**Why:** the map screen's address search already calls `nbs.search(mapMode: .mapTap, loc0: coord)` — a search around an arbitrary point with **no reference to the user's location** — and it biases to `AddressSearchObs.taiwanRegion`. Verified against the live geocoder: `Taipei 101` → 25.0336, 121.5648; `Taipei Main Station` → 25.0486, 121.5149. **English resolves**, so no IME is needed on a US keyboard. A reviewer sees the real product — a live map with free-space counts — with no setup at all.

**Alternatives rejected:**
- **A "Preview Taipei" button on the outside-coverage screen.** The obvious build before reading the code, and unnecessary: the address search already does exactly this, for reviewers and real users alike, and predates the coverage screen. Worth revisiting only as a *discoverability* question for real users — not a review problem.
- **Leading with the All tab** (the 09-18 version). Correct, and it still works from anywhere, but it demonstrates a *list* when the product is a map. Kept as the second route.
- **Simulator / Xcode location instructions** (the 09-14 draft). A reviewer has neither. Removed entirely.
- **Relying on the demo video.** Still owed (R-13) and still the strongest single artifact, but it is now belt-and-braces rather than the plan.

**The scope half is not solved by any of this.** A reviewer meets the product page before the binary, and the **description is unwritten** — the one place coverage has to be stated before install. The app name says *TW*; coverage is Greater Taipei. → R-10.

## 2026-09-19 — Terms of Use links Apple's standard EULA, not a page of our own

**Decision:** both subscription screens point `termsOfService` at `apple.com/legal/internet-services/itunes/dev/stdeula/`.

**Why:** the app ships no terms of its own, and **absent a custom EULA that is the agreement that actually governs the subscription** — so this is the correct target, not a placeholder. Guideline 3.1.2 wants privacy *and* terms reachable before purchase; only privacy was ever wired.

**Alternatives rejected:**
- **Write a terms page on the Wix site.** Real work, and it would have to be maintained and localised, to restate what Apple's EULA already says for an app with no unusual terms.
- **Point terms at the privacy-policy page.** What the old policy effectively did — it claimed terms were *"accessible at bopomofo"*, a page that does not exist. Pointing a second button at the privacy page would have been the same evasion with a working URL.
- **Leave it.** `.policies` advertises the button either way; a reviewer finding one of two destinations missing on an auto-renewable subscription is a cheap rejection to avoid.

**Revisit if** custom terms are ever written — one constant, `LegalLink.termsOfUse`.

<!-- Template:
## YYYY-MM-DD — Short title
**Decision:** What was decided.
**Why:** Constraints/motivation.
**Alternatives considered:** What was rejected and why.
**Impact:** Files/areas affected.
-->

## 2026-09-16 — No custom domain; the "relay" is a form on the site that already exists
**Decision:** do not buy a domain. Keep the **free `jimhsuyc.wixsite.com/tataro` site**, and let a contact form / Messenger link on it be the channel users see. Keep a **dedicated, non-personal mailbox** for Apple only.
**Why the question came up:** Jim wanted users to reach him without his personal address being published — "a relay in the middle, for flexibility and security" — and asked whether that removed the need for a Wix page at all.
**What made it easy:** the Wix page is **not a new thing to add — it is already load-bearing.** `https://jimhsuyc.wixsite.com/tataro/privacy-policy` is hardcoded in `SubscriptionStoreView.swift:43` and `SubscriptionScreen.swift:202` and is what the subscription sheet opens. It returns 200 logged-out. **Apple accepts a `wixsite.com` URL** for both Privacy Policy URL and Support URL; a custom domain buys polish, not compliance. Wix's domain upsell can be ignored.
**Why a form *is* the relay:** the user types, it lands in whatever inbox it points at, and no address is published. Flexible (change the destination any time), secure (nothing to harvest), free, no domain. No separate relay service is needed.
**On replacing email with Facebook entirely — no, and the reason is specific:** App Store Connect's **App Review Information** requires a contact name, phone and **email**; Apple's reviewers use it. So an address exists regardless. The real question is only whether email is the channel *users* see, and there Facebook is defensible: Taiwan's FB/Messenger usage for reaching small businesses is genuinely high, it needs no Mail account, public answers compound, and a "which city next?" post collects +1s a form cannot. Against it: **Meta can disable the page** with no appeal, comments and DMs do not tally into a demand ranking, and a logged-out visitor cannot message.
**What makes the platform risk acceptable:** the destination lives in the Gist, so **the choice is reversible in two minutes with no app release**. If the page dies, repoint `support.url` and every installed copy follows. Without remote config this would be the wrong call.
**Blocked on one thing:** `facebook.com/tataroApp` renders fine logged-out but describes *"Tataro … the Bobomofo Application"*. Pointing a confused parking user at a page about a different product is worse than pointing them nowhere. Fix the page identity, or give the app its own page.
**Impact:** no code change — `support.url` from [[decisions#2026-09-15-a-city-request-goes-to-a-url-not-a-mailto]] already accepts any of these. Runbook: [[operations#support--which-transport-and-why-url-wins]]. Detail: [[privacy-policy]].

## 2026-09-15 — A city request goes to a URL, not a mailto
**Decision:** the remote config gains `support.url` beside `support.email`, and **the URL wins when both are set**. The transport is now an operational choice made in the Gist, not a code change. Requests carry the originating screen as `?src=onboarding` / `?src=coverage`.
**Why not mailto:** it needs a configured Mail account. Someone using only Gmail's app taps the button and nothing happens — the identical dead affordance the placeholder address was pulled for, arriving by a different route. It also produces free text in an inbox that has to be tallied by hand, when the stated goal ([[decisions#2026-07-12-onboarding-copy--feedback--ratings-strategy]]) is to **rank cities by demand** — which means counting.
**Why `?src=`:** a request from the outside-coverage screen comes from someone who opened the app **where it does not work yet**. That is a materially stronger signal than a curious tap during onboarding, and the two are worth telling apart when choosing the next city. Costs nothing; an unknown query parameter is ignored by anything that does not read it.
**Options weighed:**
- **Wix form — recommended.** Structured rows, no Mail-account dependency, does not publish Jim's personal address, and the ASC **Support URL** field needs an owned page anyway, so it does double duty.
- **Facebook page — good, for a different job.** Taiwan's FB usage is genuinely high and a "which city next?" post collects +1s that a form cannot. Rejected as the *primary in-app destination* for two reasons: FB increasingly walls content from logged-out visitors, which would fail hardest for a logged-out App Review reviewer; and `facebook.com/tataroApp` — checked 2026-09-15, returns 200 with no wall — describes **Tataro / Bobomofo**, not this app. Pointing a confused parking user at a page about a different product is worse than pointing them nowhere. **A Wix page can contain a Facebook link; a Facebook page cannot reliably contain a form** — one direction composes, the other does not.
- **Keep mailto only** — rejected for the funnel reasons above.
**Deliberately kept:** `support.email` as a fallback. It costs nothing and means the decision stays reversible from the Gist.
**Consequence:** the outside-coverage ask line renders only when a destination exists, so with neither key set the screen degrades to *"We're not here yet / Right now we cover Taipei and New Taipei."* — complete and honest, just without the payoff.
**Also:** `support` gets its own `SupportConfig` type rather than borrowing `MunicipalContact` — a municipal contact has a phone and no URL, this has a URL and no phone, and sharing meant a meaningless field on one side of every use. The Gist shape is unchanged and the file's lenient hand-decoding convention is followed, so a Gist written before `url` existed still decodes.
**Impact:** `ContactConfig.swift`, `LandingScreen.swift` (its private duplicate of the mailto builder removed), `CoverageNoticeView.swift`. Commit `9a7190c`. Runbook: [[operations#support--which-transport-and-why-url-wins]].

## 2026-09-15 — Coverage is one state on `Municipal`, and it never answers questions about age
**Decision:** `Municipal.coverage` (`locating` / `denied` / `outside` / `waiting` / `covered`) is the single source every screen reads to decide whether to explain itself. It answers **only** *"is there anything to show, and if not, why"*. **Age is not its business** — that stays `AvailFreshness`, computed in the view from an injected clock.
**Why one state:** the map, the list and the watch list were all empty outside coverage, for the same reason, with three different opportunities to disagree about it. That is the mistake the watch list made before `Municipal.defaultWatchList` became its single source ([[bugs#2026-09-05-fresh-install-all-screen-showed-3-pinned-lots-cyclops-showed-none-fixed]]).
**Why the split from freshness:** the app already has one freshness vocabulary (5 / 30 minutes, `AvailFreshness`, `lastConfirmed`) used by the Cyclops cells and the map pins. Folding "how old" into coverage would have produced a second one that could drift. Coverage is event-driven; freshness is clock-driven; keeping them apart keeps each honest.
**Why a stored `var`, not a computed property:** the inputs are `CurrentValueSubject`s. Reading `.value` from a computed property registers **no dependency with `@Observable`**, so no view would ever invalidate. It is recomputed at the four points that can change the answer — the location sink, the auth sink, the fence load, the first availability pack — and logged at `.notice` so a device sitting can read the transitions from Console.app.
**Alternatives considered:**
- **Per-screen checks** — rejected, three chances to disagree and three places to fix.
- **A computed property** — rejected for the invalidation reason above; would have looked correct and updated never.
- **Reading `activeFencesVbj`** — rejected. It is written by `assessFences`, which was destroying its own input, and by the integer-truncating `convexEnclosing`. Coverage reads `allFencesVbj` through the new correct test instead.
**Impact:** new `Municipal+Coverage.swift`, `CoverageNoticeView.swift`; `Municipal`, `Municipal+Fence`, `NbsScreen`, `MncplAllScreen`, `MncplCyclopsScreen`. Commit `fb28765`.

## 2026-09-15 — Outside-coverage names the cities and asks; the ask hides when it cannot be answered
**Decision:** the outside-coverage screen names the cities covered and offers the city request. **The ask line renders only when `support.email` is configured** — unlike `LandingScreen`, which keeps its prompt visible and hides only the link.
**Why the difference from onboarding:** on `LandingScreen` the prompt sits under other content, so a promise with no button is a small wart. On the coverage screen it would be the **last line on an otherwise dead-end screen** — the entire payoff turning out to be another dead end. Without an address it degrades to *"We're not here yet / Right now we cover Taipei and New Taipei"*, which is honest and complete.
**Why name the cities rather than say "Taiwan only":** someone in Kaohsiung is also outside coverage. "Taiwan" would be a lie by omission, and the list is derived from the loaded fences so it updates itself when a zone is added.
**Consequence for Jim:** the Gist `support.email` placeholder now gates **two** screens, not one. Still open on [[jim-actions]].
**Impact:** `CoverageNoticeView.swift`, `ContactConfig.cityRequestURL` (extracted from `LandingScreen` so both surfaces share it).

## 2026-09-15 — The map shows only the coverage states the user can act on
**Decision:** the map card appears for `.denied` and `.outside` only. `.locating` and `.waiting` are excluded there, though the list screens do show them.
**Why:** `.locating` is the state of every cold launch for the second or two before the first fix. A card that flashes on every launch is a card people learn to ignore, and it would be ignored in the one case that matters. The map also already carries its own transient chrome (the 🧊 stale pill, the auth banner).
**Why the list screens differ:** an empty list with no explanation is indistinguishable from a broken list, so there "waiting for live data" is genuinely informative. A map is never blank — it still shows where you are.
**Also decided:** the notice is a **compact card**, not a takeover. `ContentUnavailableView` expands to fill what it is given, which is right for an empty list and wrong floating over a map — it grew to nearly full height and read as an undismissable modal. The map stays pannable behind the card so a curious user can still look at Taipei.
**Impact:** `CoverageNoticeView.compact`, `NbsScreen`.

## 2026-09-14 — Release-risky cleanup goes on a branch, in commits that revert independently
**Decision:** The app-icon replacement and its surrounding cleanup were done on a branch (`icon-replacement`), split so that **each commit can be reverted on its own** — in particular the deletion of the legacy icon sets is its own commit touching nothing else. `main` was left untouched.
**Why:** Jim asked for the cleanup to be reversible. Deleting 41 tracked PNGs is the kind of change that is trivial to undo *if* a restore point exists and unrecoverable if it does not — and at the time nothing in the working tree was committed at all. Committing first turned an irreversible delete into `git revert <sha>`.
**Alternatives considered:**
- **Commit straight to `main`**, as every previous commit in this project has — still reversible via `revert`, but offers no way to abandon the whole line of work in one move while an unproven icon change is in flight.
- **One big commit** — rejected; it welds the delete to the Release-only bug fixes, so undoing the icons would also undo fixes needed to compile at all.
- **A scratch backup of the files** — was taken, but it lives in a session-temporary directory and is not a durable answer.
**Implementation:** five commits (`85e4a45` fixes → `eaf1acb` alpha strip → `7ab9cf0` new icon + wiring → `5eef4fc` delete → `98f1253` `.DS_Store`), plus a safety ref `backup/icon-replacement-pre-fold`. Folding a late fix into the first commit was done by rebuilding the branch with cherry-picks rather than `rebase -i`, which is unavailable in this environment.
**Caveat carried forward:** the branch is **not compile-verified**, and a Debug build exercises none of the fixed lines. Merge only after a successful Xcode **Release/Archive** build.
**Status:** branch open, awaiting that build. Full narrative: [[archive/sessions/2026-09-11/01-session-wrap|sessions/2026-09-11/]].

## 2026-09-12 — Replace the owl app icon; adopt Icon Composer over a per-size set
**Decision:** Retire the owl app icon and replace it with `FindParkingTw.icon`, authored in **Icon Composer** and shipped as a `.icon` file, rather than maintaining the 20-PNG `AppIcon.appiconset`.
**Why:** Three independent reasons, only one of which was the upload failure.
- The old icon **drew its own rounded corners** and placed the owl's ear tufts inside the corner-radius zone, so iOS's squircle mask would have **clipped them** on every home screen.
- It carried **`yuchinghsu`** — a personal handle — across the artwork, in pink-on-pink already illegible at 1024px.
- It was an **owl**, the retired placeholder identity, on an app now called `Find Parking TW` / `找車位`. The icon was the last surviving piece of that identity and the most visible surface the app has.
The separate trigger was `ITMS-90717`: all 20 icons carried an alpha channel and `Icon1024.png` was 26% genuinely transparent, which blocked the first ASC upload.
**Why Icon Composer specifically:** the deployment target is **iOS 26.0/26.1**, so every user gets Liquid Glass and a flat legacy PNG would look a generation old. The tool also **owns the mask** — making the clipping failure impossible by construction — and generates dark / tinted / clear variants that would otherwise be drawn by hand.
**Alternatives considered:**
- **Fix the alpha and keep the owl** — rejected. It would have cleared the upload while leaving all three real problems shipping.
- **Single Size (one opaque 1024 PNG, Xcode 14+)** — viable and much simpler, kept documented as the fallback in [[app-icon]]. Rejected as the primary because it forfeits Liquid Glass on an iOS-26-only app.
- **Keep the per-size appiconset** — rejected; it is precisely what let one bad file block an upload.
**Consequence discovered immediately:** adding the `.icon` file does **not** make it the icon. `ASSETCATALOG_COMPILER_APPICON_NAME` must be changed for both targets, and the old set must not be deleted until that is verified. Pattern: [[swift-patterns#adding-a-file-to-the-project-is-not-the-same-as-the-project-using-it]].
**Status:** icon authored; **wiring not yet done** as of 2026-09-12. Full record: [[app-icon]].

## 2026-09-10 — App name: Find Parking TW / 找車位
**Decision:** The app is **`Find Parking TW`** in English and **`找車位`** in Chinese. Scope lives in the **App Store Subtitle**, not the name.
**Why not `Find Parking Taipei`, renamed later:** Jim asked whether to scope the name to Taipei now and widen it on expansion. Rejected for three reasons:
- **Renaming costs most exactly when you can least afford it.** The App Store name is changeable with a version submission, but the search ranking accumulated against the old name is not — and every link, review and word-of-mouth reference still points at it. That bill falls due at the moment of growth.
- **The Chinese name has no city in it.** 找車位 is scope-free, so scoping only the English half would make the two storefronts describe different products and force a rename of half the identity later.
- **The Subtitle field exists for exactly this** — 30 characters, shown under the name in search results, and changeable every release at no brand cost. `Taipei & New Taipei parking` (27/30). Someone searching "Taipei parking" still matches on it, so no traffic is lost.
**"TW" is a market marker, not a coverage claim** — it reads as *the Taiwan edition*, which is why it avoids the over-promise that `Find Parking Taiwan` would carry while covering two cities.
**When this would have gone the other way:** if expansion were expected to take years rather than months, "Taipei" would be honest for long enough to be worth the eventual rename. The New Taipei feed being ~30% dead is a hint that adding cities is not quick, so this is worth revisiting if a third city is still not in sight in a year.
**Implementation — one source of truth:** both names live in the new `hootowl/InfoPlist.xcstrings` as a localised `CFBundleDisplayName`. English and 中文 are deliberately **not** translations of each other. Removed: `Park-Chia` from build settings, the app name from the location permission prompt (iOS already prints the name above that line, so repeating it guaranteed staleness), and `LandingScreen`'s hardcoded 車停對, which was two names out of date and invisible to anyone editing the string catalogue.
**Also fixed by the same change:** `NSLocationWhenInUseUsageDescription` and `NSUserTrackingUsageDescription` are now localised, which was the last user-visible English in a Chinese build.

## 2026-09-08 — Ship to Taiwan, US and Japan only; EEA/UK and mainland China are gated
**Decision:** App Store availability is set by hand to **Taiwan, US, Japan, Hong Kong and Macau** (HK/Macau confirmed 2026-09-08). **EEA/UK and mainland China are excluded**, each behind a documented gate that must be cleared before they are ever enabled.
**Why not "ship everywhere and let it break where it breaks":** Jim's instinct — reasonable on its face — was that the app would simply be blocked where it does not comply, which they could live with. It does not degrade that gracefully:
- **EEA/UK is a Google policy violation, not a quiet block.** Google has required a certified consent platform (CMP) to serve ads to EEA/UK users since January 2024. The optimistic outcome is lost revenue in a region with no users; the outcome worth planning around is **AdMob policy enforcement on the account, which is not scoped to the region that triggered it** — ads stopping globally is a far worse failure than ads never starting in Europe. GDPR also applies to Jim as publisher, independently of Google.
- **Mainland China does not ship at all.** Apple gates submission on an **ICP filing (备案)**, which needs a Chinese entity or agent. It is not a runtime degradation.
**The argument that settled it:** including those regions **buys nothing**. The app shows Taipei and New Taipei parking, so a user in the EEA or mainland China has no use for it — the trade is policy and legal exposure for approximately zero downloads. Risk with no matching reward, rather than a cheap risk worth taking.
**Why excluding costs nothing:** App Store availability is changed at any time with **no new build**. Starting narrow is fully reversible, so there is no option value in shipping wide early.
**Alternatives considered:**
- **Ship worldwide and add UMP later** — rejected: it accepts the enforcement window in exchange for users who cannot use the app.
- **Add UMP now and ship worldwide** — rejected as premature. UMP is a small, well-understood integration; it should be done when an EEA audience actually exists, not speculatively.
- **Include mainland China for Chinese-speaking reach** — rejected; **Hong Kong and Macau are separate territories** with no ICP requirement, working AdMob, and existing 中文 support. They serve that goal without the gate.
**Standing rule recorded for future decisions:** before adding any territory, ask who there can use a Taipei parking app. **Coverage should lead availability, not the other way round.**
**HK/Macau, added 2026-09-08:** zero-cost in the literal sense — no consent platform (Google's CMP requirement is EEA/UK-specific), no ICP, AdMob serves, and `zh-Hant` already covers them via `zh-HK` fallback. Also the best-reasoned non-Taiwan market on the list: Taiwan is a major destination for Hong Kong travellers, which passes the "who there can use a Taipei parking app" test more convincingly than US or Japan do.
**Impact:** no code. App Store Connect availability (⚠️ which **defaults to all territories**), and the gate table in [[operations#gate-table--read-this-before-adding-any-territory]].

## 2026-09-07 — The remote config decodes leniently, field by field
**Decision:** `ContactConfig` and `MunicipalContact` get hand-written `init(from:)` using `decodeIfPresent` with defaults, instead of Swift's synthesized `Decodable`. Every key in the Gist is optional and degrades on its own.
**Why:** Swift's synthesized decoder calls `decode(_:forKey:)` for a non-optional property **even when the property has a default value** — defaults are not consulted. So `"support": { "email": "you@x.com" }` with no `"phone"` threw `keyNotFound`, and because one bad field aborts the whole container it discarded **the entire config**, including the fields that were correct. The app then silently kept serving stale cached values; the only trace was one `ffl(.error)` and an earcon.

This was not theoretical — it is exactly the JSON I handed Jim to paste, verified failing before the fix (`DecodingError.keyNotFound: Key 'phone' not found. Path: support`). It would have looked like "the new onboarding buttons don't work" and cost a debugging session on a config typo.
**Why it matters more than a normal robustness tweak:** this file is edited **operationally** — by hand, in a browser, months apart, by someone who has said plainly they will not remember the schema. An all-or-nothing decoder makes a forgotten key delete the whole configuration. It has to fail one field at a time or the mechanism is a trap.
**Alternatives considered:**
- **Document the required keys and move on** — rejected. It puts the burden on remembering a schema, which is the thing being designed around. The runbook now says "you cannot break one field by leaving another out", which is only honest because the code makes it true.
- **Make every property Optional** — works, but pushes `?? ""` into every call site and changes the public shape of the type for a decoding-only problem.
- **A third-party lenient-decoding helper** — a dependency for four fields.
**Implementation:** both inits live in **extensions**, deliberately: an initializer written in the struct body would suppress the memberwise init that `loadCached()`'s `#if DEBUG` branch uses. `CodingKeys` declared explicitly in each extension rather than relying on synthesis. Same file as the type declarations, per [[feedback-codable-synthesis-same-file]].
**Validation:** five cases verified with a standalone `swift` script before the change was trusted — the JSON handed to Jim, the Gist as it lives today, `{}`, a contacts entry missing `phone`, and the memberwise init still compiling. All pass. **Still not compile-verified inside the app** — the CLI cannot build this project.
**Impact:** `hootowl/network/ContactConfig.swift`. Operational consequences written up in the new [[operations]] runbook.

## 2026-09-06 — City-request feedback rides the existing Gist contact config
**Decision:** The onboarding "Tell us where to go next →" link opens a **`mailto:`** draft, and the address comes from a new optional **`support`** key in the Gist-backed `ContactConfig` — the same file that already carries the per-municipality data-quality contacts.
**Why:** [[onboarding]] left the transport open (`mailto:` vs. a hosted form) with `mailto:` as the standing recommendation because it ships today and migrating later does not change the copy. What was missing was *which address* — and hardcoding one in source means an app release to change it, plus a personal address baked into a shipping binary. `ContactConfig` already solved exactly that problem for the municipal contacts: a JSON blob on a Gist, fetched at launch, cached in `UserDefaults` so it works offline, editable without a release. Reusing it makes the address a config value rather than a code constant, and it costs four lines.
**Alternatives considered:**
- **Constant in `LandingScreen` behind a `#warning`** — matches the file's existing `#warning("chinese app name ")` idiom, but requires an App Store release to change the destination of the app's only feedback channel. Rejected.
- **A hosted form** — better once volume justifies it, but it is infrastructure to stand up and the copy is identical either way. Still the documented upgrade path.
- **Firebase Remote Config** — already rejected for this exact job in `ContactConfig.swift`'s own header comment; nothing has changed.
**Two details that matter:**
- `support` is **`MunicipalContact?`**, not a defaulted non-optional. Swift's synthesized `Decodable` throws `keyNotFound` for a missing key on a non-optional property *even when it has a default value* — so a defaulted `var support: MunicipalContact = .init()` would break decoding of the Gist as it exists today. Optional gets `decodeIfPresent` and stays backward compatible. (The same trap is latent on `version: Int = 0`, which the file's own doc comment shows being omitted in one example.)
- **No address configured → the nudge hides itself**, and a `.notice` fires after the fetch has had its chance. A visible link that opens nothing is worse than no link, but a silently absent affordance with no log is the invisible-failure pattern that cost the whole Cyclops arc. The `#if DEBUG` defaults in `loadCached()` gained a `test-support@example.com` so the link is always present while developing.
**Impact:** `hootowl/network/ContactConfig.swift` (`support`, `supportEmail`, DEBUG defaults, header doc), `hootowl/UI/onboard/LandingScreen.swift` (`cityRequestURL`).
**Owed:** Jim adds `"support": { "email": "…" }` to the Gist. Until then the link is hidden in release builds.
**Validation:** working tree only, not committed, **not compile-verified** — the CLI still cannot build this project.

## 2026-09-05 — Cyclops first-run seed: landmarks, from a single source
**Decision:** `Municipal.defaultWatchList` is the one place the first-run Cyclops watch list is defined, and it holds **landmarks** — 台北101 (`TPE0374`), 大安森林公園 (`TPE0095`), 府前廣場 (`TPE0096`).
**Why landmarks:** these cells are the first thing a new user sees, so their job is to *explain what the screen is*. The previous seed was three 文山區 lots — our neighbourhood, and meaningless to a user in 信義區 or someone visiting. All three replacements are large enough that the counts actually move, and they sit at very different occupancies, so the scarcity colouring visibly does something on first launch instead of showing three similar numbers.
**Why a single source:** the seed was a literal in two view files that could drift apart silently, and Municipal — which owns the list Cyclops renders — had no default at all. That combination produced a real first-run bug; see [[bugs#2026-09-05-fresh-install-all-screen-showed-3-pinned-lots-cyclops-showed-none-fixed]].
**Deliberate distinction:** a **missing** stored list seeds; an **empty** one does not. Unpin everything and the instructor view comes back. Resurrecting defaults under a user who cleared them would be worse than an empty screen.
**Also decided:** `MncplAllScreen` routes writes through `municipal.setWatchList()` rather than writing `@AppStorage` itself, so Municipal is the only writer. The `UserDefaults.didChangeNotification` observer in `Municipal+Cyclops` is now belt-and-braces rather than the actual sync mechanism.
**Not done:** `AllTpeParkingScreen` still takes its live list from `repository.pinnedPidVbj` — a genuinely separate legacy path. Only its seed literal was replaced. Rewiring it is its own job.
**Impact:** `Municipal+Cyclops.swift`, `MncplAllScreen.swift`, `AllTpeParkingScreen.swift`. Committed `881652b`.

## 2026-09-05 — Onboarding goes blunt/utilitarian, and Cyclops gets its own screen
**Decision:** Screen-1 headline lane = **3, blunt/utilitarian** ("Live parking. Right now."), and screen 2 is rewritten to be **about Cyclops** rather than mentioning it in passing. Full copy in [[onboarding]] under the REVISED section.
**Why (Jim):** *"most of the app out there using Map, we do that too, but Cyclops is our differential feature (if it clicks, there will be clones, but that's life). 2 is OK too, but not Cyclops highlighting enough."* The tone pick and the structural pick came from the same insight: the earlier draft sold **coverage** on screen 1 — which every competitor also has — and gave the actual differentiator four words on screen 2. Onboarding should lead with what only this app does.
**What changes beyond the headline:** the playful owl asides go with the playful lane. Their two jobs are preserved as plain copy — freshness honesty moves into the Cyclops screen (where it now also describes the age-based dimming shipped 2026-09-04, so copy and app agree), and the privacy reassurance becomes a clause on screen 3. **The owl remains the app's identity elsewhere**; it is only out of the onboarding.
**Alternatives considered:**
- Lane 1 (playful owl) — rejected by Jim; the mascot voice made the copy charming but left the differentiator unstated.
- Lane 2 (confident/clean, "Know there's a space before you go") — Jim: "OK too, but not Cyclops highlighting enough."
- Keeping Cyclops on screen 2 as a sub-point — rejected; that is what made lanes 1 and 2 feel undifferentiated.
- Leading with Cyclops on screen 1 — not taken. A new user needs the category promise before the twist; screen 1 says what it is, screen 2 says why this one.
**Scope note:** this is the **English** lane only. 中文 is unwritten and is a separate call — a blunt English line does not force a blunt Chinese one.
**Impact:** no code yet. `hootowl/UI/onboard/` is still 2024 scaffolding. Next: `Localizable.xcstrings` batch (English filled, 中文 blank), then wire `LandingScreen` (ob0) and build ob1/ob2. Feedback transport (mailto vs hosted form) is still undecided.

## 2026-08-31 — Cyclops availability freshness is derived from `MncplParkAvPack.converted`, never from the trail
**Decision:** Cache-seeded Cyclops numbers are colour-coded by age: `<5 min` keeps the existing scarcity colour, `5–30 min` → `.primary`, `≥30 min` → `.secondary`. The age comes from **`MncplParkAvPack.converted`**, plumbed per-lot into a new `observed: Date?` on `CyclopsItem` via a `parkId → converted` map built in `refreshCyclops()`. New `AvailFreshness` enum owns the thresholds.
**Why not the obvious source:** `carTrail.last?.time` is wrong in both directions. The trail only appends when the count *changes*, so an unchanged-but-fresh lot reads as old; and `CyclopsModel` isn't cached, so on cold launch `oldTrails` is nil and the trail stamps `Date()` onto disk-loaded data — making hours-old numbers look brand new. That is precisely the bug the feature exists to prevent. Written into the `AvailFreshness` doc comment so it isn't re-derived.
**Why no new persistence:** Jim's ask assumed the saved time needed saving. It already is — `MncplParkAvPack` is `Codable`, the cache stores whole packs, and `seedFromCache()` already restores `availableTime` from `converted`. No cache-format change, so no migration for existing installs.
**Why per-lot, not per-screen:** a watchList spanning Taipei + New Taipei has feeds landing minutes apart. Keyed by which pack actually contained the lot, not by `mncplInfo?.mncpl` — that is nil exactly in the degraded case where the freshness label matters most.
**Why a ticker:** staleness only matters when polling has stopped, which is when nothing emits to redraw. `TimelineView(.everyMinute)` — system-aligned, coalesces across cells, stops on background so it doesn't reopen the battery question.
**Deviation from the literal spec (Jim's call):** spec said "white"; implemented as `.primary`, and "grey" as `.secondary`. `MncplCyclopsScreen` only forces dark mode while *pinned*, so a literal `.white` number is invisible on an unpinned light-mode device. `.primary`/`.secondary` preserve the intended desaturation ramp (coloured → neutral → dimmed) in both schemes. One-line revert in `AvailFreshness.heroColor` if Jim wants literal white.
**Alternatives considered:**
- Add a new `savedAt` field to the cache envelope — rejected, `converted` already carries it per-pack and is strictly more precise than a whole-snapshot write time.
- Colour by `CachedSnapshot.written` — rejected; that's one timestamp for all municipalities and is only set on write, not on live updates.
- Staleness as a badge/label instead of recolouring the number — rejected for now; Jim asked for colour, and the hero number is the only thing read at a glance while driving.
**Impact:** `CyclopsModel.swift` (enum + `observed` + defaulted `observedAt:` param), `Municipal+Cyclops.swift` (the map), `CyclopsView.swift` (TimelineView + colour override), `MncplCyclopsScreen.swift` (toolbar timestamp on the same ramp). All new call-site params are defaulted, so `MncplCyclopsScreen0000` and the two Nbs construction sites compile untouched. **No new files** — `AvailFreshness` lives in `CyclopsModel.swift` to avoid the target-membership trap.
**Status:** working tree, **not committed, not compile-verified** (same `Package.resolved`/`ConcaveHull` CLI blocker as #5). Full write-up: [[01-cyclops-cache-freshness]].

## 2026-08-31 — Every session gets a dated working folder, created by default
**Decision:** Every working session opens a folder `projects/HootOwl/sessions/YYYY-MM-DD/` and writes its long-form output there as numbered notes (`00-where-we-left-off.md`, `01-<topic>.md`, …). **This is now default behaviour — Jim does not have to ask for it.** First folder: `sessions/2026-08-31/`. This supersedes the flat `sessions/YYYY-MM-DD-<topic>.md` file convention from [[decisions#2026-08-13-long-form-output-goes-in-the-vault-dated-session-notes-get-their-own-folder]]; the two existing flat notes (`2026-08-13-session-start.md`, `2026-08-17-status-reset.md`) stay where they are — dated notes are never rewritten.
**Why:** Jim's request, verbatim: *"maybe you can create the working folder using date like 2026-08-31 in the obsidian so I can go back anytime and check, can we make this default behavior in the future?"* Two motivations, both stated: the terminal is not Jim's reading surface for anything long, and they want to **return to it later**. A folder-per-date beats a file-per-date because a session usually produces more than one piece of long-form output, and piling them into one file — or scattering them across the flat `sessions/` list — loses the grouping that makes "what happened that day" answerable at a glance.
**Alternatives considered:**
- Keep one flat dated file per session — rejected; a session with a briefing *and* an investigation *and* an option menu has to either concatenate them or invent three sibling filenames with no visual grouping.
- Ask each session whether to create the folder — rejected; Jim explicitly asked for it to be default.
- Put the folder at vault root rather than under `projects/HootOwl/` — rejected; sessions are project work and other projects (Tesla, Miyazaki Trip) already live under `projects/`.
**Convention:** `00-` is always the session-start / where-we-left-off note. Later notes number upward in the order they were written. Notes are **immutable once written** — corrections go in a later note or in the forward-looking status notes, per [[decisions#2026-08-07-vault-correction-convention-fix-forward-looking-status-preserve-dated-entries]].
**Tooling:** written with direct file tools + `mkdir -p`, not MCP. Reinforced this session — **MCP `read-note` also stalls**, not just writes. Five parallel `read-note` calls hung past 120s and had to be killed; the same reads via `Read`/`grep` on `~/obsidianV0` returned instantly. **Go straight to direct file access for all vault operations, reads included.** Corrects the narrower "writes are the stall-prone operation" note in the 2026-08-13 entry.
**Permissions** *(the paths below are one machine's — each Mac needs its own; see [[working-agreements#paths-differ-per-machine]])*: Jim also asked that vault writes happen *without prompting*. Memory alone can't do that — the prompt is a harness permission gate, not a behaviour choice. Added to `.claude/settings.local.json` (project-local, gitignored): `Read`/`Write`/`Edit` on `//Users/jimhsu/obsidianV0/**`, `Bash(mkdir -p|ls|find|grep …/obsidianV0/*)`, and `permissions.additionalDirectories: ["/Users/jimhsu/obsidianV0"]` so the out-of-tree vault is in scope. Previously only three narrow `Read` globs were allowlisted, which is why every write still stopped for approval.
**Impact:** No code. New folder `projects/HootOwl/sessions/2026-08-31/` + first note. Pointer callout in [[CURRENT]] updated. `.claude/settings.local.json` permissions extended. Auto-memory `feedback-longform-to-obsidian` and `feedback-skip-obsidian` updated.

## 2026-08-20 — `CLLocationManager` dedupe (battery #5)
**Decision:** `Municipal` creates exactly one `CLLocationManager`. The assignment in `init()` (`Municipal.swift:127`) is the canonical one; `wire0()` configures that instance rather than replacing it. The redundant `self.locationMan = CLLocationManager()` at the top of `wire0()` is deleted, with a WHY comment left in its place.
**Why:** `locationMan` is a non-optional `var` (`Municipal.swift:44`), so it *must* be assigned before `super.init()` — that constraint is real and the `init()` assignment can't simply be removed instead. `wire0()` then threw that instance away and built a second, which received all the configuration (`delegate`, `desiredAccuracy`, `distanceFilter`). The discarded one was never configured and never started, so this was pure waste, but it also left genuine ambiguity about which manager the lifecycle calls (`startUpdateLocation()` / `stopUpdateLocation()`, added in Phase 3) were acting on. Closing the last item on the pre-release shortlist.
**Alternatives considered:**
- Make `locationMan` optional / lazy so only `wire0()` creates it — rejected as a larger change touching every use site, for no behavioural gain.
- Leave it alone — rejected; it was already logged as the last shortlist item, and the Phase 3 lifecycle work made the ambiguity worth removing.
**Impact:**
- `hootowl/Municipalities/framework/Municipal.swift` — one line deleted from `wire0()`, two comment lines added. Exactly one `locationMan =` site remains project-wide (was two).
**Status:** Working tree only, **not committed, not compile-verified.** `xcodebuild` can't build from the CLI here — `Package.resolved` is gitignored, so SPM tries to re-resolve `ConcaveHull` over the network and fails (pre-existing since `dfa738f`, unrelated). Build once in Xcode. Full caveat in [[battery#decision-log-append-as-decisions-are-taken]].
**Battery note:** this is **code-health, not a battery win** — the GPS chip is shared, so two managers never drew double power. Recorded under #5 because that's where the shortlist tracked it.

See [[battery]] for the shortlist this closes.

## 2026-08-13 — Long-form output goes in the vault; dated session notes get their own folder
**Decision:** Long explanations — session briefings, investigations, plans, option menus — are **written into the vault**, not delivered as terminal output. The terminal reply is reduced to a short summary plus a pointer to the note. New folder `projects/HootOwl/sessions/` holds dated session notes named `YYYY-MM-DD-<topic>.md`. First note: [[2026-08-13-session-start]]. Jim also encouraged creating folders freely rather than piling new content into existing files.
**Why:** Jim's request, verbatim: *"I prefer you to write long statement into Obsidian for me to read, you can organize them into folders too."* The terminal is not Jim's reading surface — long output scrolls away, isn't searchable later, and doesn't survive the session. The vault is what Jim actually reads and what the next session loads at START.
**Why a separate folder rather than growing `CURRENT.md`:** [[CURRENT]] must read as *current*. Accumulating narrative inside it is precisely the mechanism that produced the stale Phase-3 and #5 claims corrected in the 2026-08-07 reconciliation — a status note that has become a journal stops being trustworthy as status. Dated session notes are append-only and can't become wrong later, so they can be as long as they need to be. This is the same principle already recorded in [[decisions#2026-08-07-vault-correction-convention-fix-forward-looking-status-preserve-dated-entries]], applied to a new content type.
**Division of labour across the vault:**
- `projects/HootOwl/sessions/` — dated briefings, investigations, long-form reasoning. **Immutable after writing.**
- [[CURRENT]] — short, current-state-only. Overwritten as things change. Now carries a pointer callout to the sessions folder.
- [[battery]], [[onboarding]], [[cyclops-first-run]] — standalone topic notes, updated **inline as work happens** (existing convention, unchanged).
- [[decisions]] / [[bugs]] — atomic entries, newest at top.
**Alternatives considered:**
- Keep writing long summaries to the terminal and let the vault hold only structured notes — rejected, this is the behaviour Jim asked to change.
- Put session briefings in `CURRENT.md` — rejected per the drift argument above.
- One rolling `sessions.md` file instead of one file per session — rejected; it would grow unbounded and lose the property that each note is a self-contained snapshot readable on its own.
**Impact:** No code. New folder `projects/HootOwl/sessions/` + first note; pointer callout added near the top of [[CURRENT]]. Saved to auto-memory as `feedback-longform-to-obsidian`.
**Tooling note:** MCP `create-note` stalled past 120s writing the first session note and had to be `TaskStop`ped; the note was written with the normal file tools instead. Reads via MCP were fine in the same session. **Writes are the stall-prone MCP operation** — go straight to direct file access for creates/edits, and `mkdir -p` parent folders yourself. Recorded in auto-memory `feedback-obsidian-mcp-config`.

## 2026-08-07 — Cyclops 🕐 fix sequencing: verify assumption + device run before any edit
**Decision:** The Cyclops first-run 🕐 bug was traced to root cause, but **no code was changed**. Fixes are gated behind two checks, in this order: (1) confirm `MncplParkItemAvail.parkId` carries the same `tpe_`/`ntpc_` prefix the watchList uses (`CyclopsModel.swift:112`); (2) one fresh-install device run to see whether the clock clears after ~15–20s or genuinely never. Only then apply the two one-liners.
**Why:** Static reading proves a **≥16s** blank window on any cache-less launch. It does **not** prove the reported *"forever"*. Shipping the fix and closing the bug without the device run risks declaring victory over 16 seconds while an indefinite stall (a `minuteFlow` bail-out at `Mu1Base+Ext.swift:144–177`) survives. Jim also chose to read the code himself before edits.
**The two staged fixes:**
- **Immediate `minuteFlow()` at the end of `activate()`** (`Mu1Base+Ext.swift:15–49`), mirroring what `resumePolling()` already does at `:78`. One line.
- **`allFencesVbj.send(enclosing)` → `activeFencesVbj.send(enclosing)`** (`Municipal+Ext.swift:135`). One word.
**Why fix #2 now despite being latent:** nothing currently reads `activeFencesVbj` for activation, so it does no damage today. But it *destructively narrows* the full fence list — a user outside all fences collapses `allFencesVbj` to `[]`, after which every `assessFences` throws `.noFences` permanently. It is a landmine directly under the planned multi-city expansion, and would surface as *"the new city doesn't work."* Cheap insurance.
**Alternatives considered:**
- Apply both fixes immediately and move on — rejected; would likely mask rather than resolve, and Jim wanted to review first.
- Fix only the clock and leave the fence typo — rejected; one word now vs. a confusing regression later.
- Treat it as a first-run-only cosmetic issue — rejected once the 24h cache expiry (`Municipal+Cache.swift:47`) showed it recurs routinely for episodic parking use.
**Impact:** No files changed. Full investigation: [[cyclops-first-run]]. Bug entry: [[bugs#2026-08-07-cyclops-shows-on-every-cache-less-launch-investigated-not-fixed]].

## 2026-08-07 — Fence-driven zone activation is an open design decision, not a patch
**Decision:** `ActDeActOnes(ids:)` (`Municipal+Ext.swift:165–175`) has **zero callers** and `activeIds` at `:158` is computed and discarded — the fence→activation link its own comment promises was never wired. **Do not wire it opportunistically.** Log it as an open decision and settle the activation policy deliberately.
**Why:** Turning it on changes *which zones fetch for whom* — a behavioural change with correctness, coverage, and battery consequences. It is not a bug fix. Wiring it while `Municipal+Ext.swift:135` is still broken would immediately break users outside covered fences.
**Current behaviour:** all protos activate unconditionally via `loadedProtos.map({ $0.activate() })` at `Municipal+Ext.swift:43`, so every user polls every zone regardless of location.
**Cost of leaving it:** (a) works against the #1/#6/#9/Phase-3 battery wins and **confounds the deferred Energy Impact measurement** — some measured drain is zones the user isn't in; (b) cost is linear in cities — tolerable at two, meaningful at six, plus multiplied load on public open-data endpoints that may rate-limit.
**Open questions to settle before implementing:** what activates a zone when location is unknown or permission is denied? Does a user near a boundary keep both zones warm? Is there a manual override for someone checking a destination city remotely?
**Sequencing:** fix `Municipal+Ext.swift:135` first — fence-driven activation is unsafe until `activeFencesVbj` is actually populated.
**Impact:** No files changed. Context: [[cyclops-first-run]] (Finding 3); confound warning added to [[battery]]'s measurement log.

## 2026-08-07 — Vault correction convention: fix forward-looking status, preserve dated entries
**Decision:** When vault notes drift from reality, correct **status and forward-looking claims** in place, but leave **dated journal/decision entries as originally written**. Record the discrepancy in a dated reconciliation section rather than editing history.
**Why:** Dated entries are a record of what was known and true on that date. Silently rewriting them destroys the ability to reconstruct how a decision was reached, and makes the notes untrustworthy in a subtler way than being out of date. Status claims, by contrast, are read as *current* and are actively harmful when stale — `CURRENT.md` telling the next session that Phase 3 was uncommitted would have caused real re-tread.
**Applied 2026-08-07/08 after verifying against `git log`:** Phase 3 committed `aa6b02a` (not uncommitted); #9 committed `04e2165` (not uncommitted); #5 target is `Municipal.swift:127` + `:169` (not 122/160 — file shifted); HEAD is `860f82d`, not `61eec92`.
**Impact:** [[CURRENT]] rewritten; [[battery]] status + option table + shortlist corrected, with a `[!info]` callout and a dated **Reconciliation — 2026-08-07** section; [[decisions]] defer-list line numbers; auto-memory `project_battery_drain.md` + `MEMORY.md` index hook (both would otherwise have re-seeded the error into future sessions). Dated Decision-log entries in [[battery]] left untouched by design.

## 2026-07-12 — Onboarding copy + feedback + ratings strategy
**Decision:** Author the 3-page onboarding flow (the `hootowl/UI/onboard/` swipe framework) as **parking-only**, **playful owl-mascot voice**, **no app name baked into copy**, with **freshness-honest** wording, plus a **compliant ratings/feedback loop** that decouples App Store ratings from feature requests. Full living copy in [[onboarding]].
**Why:** First-run is the only surface most users actually read ("nobody reads docs" — Jim), so it must be tight and do the persuasion + permission-priming + expectation-setting all at once, without over-promising.
**Key sub-decisions:**
- **Scope = parking only.** Bus tracking exists but is not sold in onboarding. Launch = Taipei + New Taipei (80/20); expansion is *maybe*, gated on feedback — so coverage copy is present-tense and honest ("Now live: Taipei & New Taipei"), never a promise.
- **Coverage limitation reframed as a request:** "Not your city yet? Tell me where to fly next →" turns "we don't cover you" into user agency + a demand signal.
- **No app name in user-facing copy.** "HootOwl" is a working name that will likely change and will have a *very different* Chinese name. Owl voice never says the name, so it survives a rename. Use `{APP}` placeholder only if a name slot is unavoidable. Saved to auto-memory as [[app-name-is-a-placeholder]].
- **Voice = owl mascot** (nocturnal, watchful, smug, privacy-respecting in character). Playful OK per Jim.
- **Freshness honesty (important):** never claim a fixed cadence. Rejected "Fresh numbers, every minute" — the source (city open data) publishes every ~2–5 min and publish timing is beyond us. Chosen: "Always the latest count / I grab each lot's newest numbers the moment the city publishes them" + owl aside "As fresh as the source allows." Protects against bad-faith "this is fraud" complaints and aligns with the in-app "Updated"/DQI timestamp.
- **Location screen** pre-primes benefit + privacy right before the system dialog ("Only while you're here — I don't follow you home"), which is literally true (`WhenInUse`, no `UIBackgroundModes`).
**Ratings/feedback — rejected vs. chosen:**
- **Rejected (Jim's initial instinct):** suggest 5-star, collect city requests inside the App Store review, prioritize cities for 5-star reviewers, and state this in onboarding. This violates App Store rules — you can't steer users to 5 specifically, must use the native review sheet (can't preset stars), and **can't offer incentives/priority in exchange for reviews** (incentivized/gated reviews). Reviews are also a poor request inbox (no private reply/follow-up). Documenting the deal in onboarding would be evidence for rejection.
- **Chosen (decouple the two goals):** (1) Ratings via native `@Environment(\.requestReview)` / `SKStoreReviewController` at a **win moment** (e.g. 3rd time a pinned lot shows spaces), **never in onboarding**; no custom text, no preset stars. (2) City/feature requests via an **owned channel** (mailto → later a form), captured in Jim's inbox. (3) Prioritize cities by **counting demand**, not by star rating, then **close the loop** ("You asked for Taichung — it's live") which earns 5-stars honestly. Settings gets "Request a city", "Send feedback", and a neutral "Rate the app". Saved to auto-memory as [[app-store-ratings-and-feedback-policy]].
**Impact:** No code yet — copy + strategy only. When implemented: `hootowl/UI/onboard/` (`LandingScreen`/ob0, build out `ob1`/`ob2`), a `Localizable.xcstrings` batch (English + blank 中文), a feedback transport (mailto/form), the `requestReview` win-moment trigger, and Settings entries.
**Status:** copy drafted, awaiting Jim's final headline-lane pick + the xcstrings batch. See [[onboarding]] for the living copy and open TODOs.

## 2026-06-25 — scenePhase pause/resume handler (Phase 3 — #2 + #3)
**Decision:** Pause GPS and the active protos' daily/minutely timers on `scenePhase == .background`, and resume them (plus one immediate availability fetch) on `.active`. `.inactive` is a deliberate no-op. Implemented per all four recommended answers from the 2026-06-24 pre-implementation brief: (1) `ReceiptObs.timer` left running, (2) immediate refresh on `.active` = yes, (3) wiring = direct calls from App root, (4) #2 + #3 shipped together. Closes the foreground-idle drain window (screen dimmed, app still foreground, GPS + timers running until iOS suspends ~5–30s; no `UIBackgroundModes` declared).
**Why:** The drain hypothesis is foreground-idle, not true background. #1 (GPS accuracy) and #6 (timer tolerance) reduced the per-tick cost; Phase 3 eliminates the wasted ticks entirely while the app is backgrounded. Pairs with Phase 2's cache: cold/resumed launches now seed from disk *and* kick an immediate live fetch on `.active`.
**Scope narrowed vs. the 2026-06-24 brief — only the Municipal-owned live path is touched (GPS + the active protos `TaipeiObs` / `NewTaipeiCityObs`).** The brief had proposed also adding pause/resume to `CyclopsObs` and `SourceBase`; on implementation both were deliberately left out:
- `CyclopsObs` drives the debug `CyclopsScreen2` and `Zone2 SourceBase` drives `ZoneRetrieveScreen` — both are view-local, only tick while their screen is visible, and are **not reachable from the app root**, so there's no handle to pause them from the lifecycle handler.
- Cyclops *display* refresh is driven by `parkInfoVbj` / `parkAvailVbj`, so pausing the proto timers already stops the cyclops network work indirectly.
**Alternatives considered:**
- Tear down on `.inactive` — rejected. `.inactive` fires transiently for alerts / Notification Center pull-down / multitasking; tearing down there causes thrash. Only `.background` tears down.
- NotificationCenter broadcast or a central `AppLifecycle` observable (brief options b/c) — rejected per recommendation (a). Phase 1b already made `Municipal` the central orchestrator; one `.onChange` covers GPS + the active protos' timers.
- Pause `ReceiptObs.timer` too — rejected (decision #1). Left running so StoreKit purchase retries can still validate during the brief background-before-suspension window; cost is a few timer fires.
- Skip the immediate `.active` refresh and let the next regular tick handle it — rejected (decision #2). Even with Phase 2's cache softening staleness, a resume fires one immediate fetch so counts are live, not up-to-a-minute old.
- Split #2 and #3 into separate changes — rejected (decision #4). They share the same handler; splitting doubles scaffolding for marginal safety.
**Implementation:**
- **New file** `hootowl/Municipalities/framework/Municipal+Lifecycle.swift` — `pauseForBackground()` (calls `stopUpdateLocation()`, then `activeProtos.forEach { $0.pausePolling() }`) and `resumeForForeground()` (calls `startUpdateLocation()`, then `activeProtos.forEach { $0.resumePolling() }`). Both log via `ffl(…,.info)`. File header documents the scope-narrowing rationale.
- `hootowl/Municipalities/framework/Mu1Proto.swift:72-76` — added `pausePolling()` / `resumePolling()` to the `Mu1Proto` protocol (default impls in `Mu1Base+Ext.swift`), so the lifecycle handler can iterate `activeProtos` generically.
- `hootowl/Municipalities/framework/Mu1Base+Ext.swift` — `pausePolling()`: `dailyTimerSubscription?.cancel()` + `minutelyTimerCancellable?.cancel()` then `minutelyTimerCancellable = nil` (so `setMinutelyTimer()`'s nil-guard re-creates it on resume); does **not** touch `isActive`/fence state; idempotent for rapid background→foreground cycles. `resumePolling()`: guards `isActive` (skips if inactive), then `startTimerRetrievDaily()` + `setMinutelyTimer()` + `Task.detached { await minuteFlow() }` for the immediate fetch.
- `hootowl/App/hootowlApp.swift` — added `@Environment(\.scenePhase) private var scenePhase` and a `.onChange(of: scenePhase)` on the root scene: `.active → municipal.resumeForForeground()`, `.background → municipal.pauseForBackground()`, `.inactive → break`, `@unknown default → break`.
- Immediate-refresh path uses the existing `minuteFlow()` (not `Repository.shared.netRetrieve(...)` as the brief had guessed) — `minuteFlow()` is the proto's own availability-fetch entry point.
**Idempotency / races:** `pausePolling()` is safe to call twice (double `?.cancel()` is harmless). `resumePolling()` is safe because the timer-start helpers already begin with `?.cancel()` (de-dup pattern). The `isActive` guard in `resumePolling()` prevents resuming a proto that was never started.
**Defer-list:** Phase 4 (Layer B2 — cyclops trail history persistence) and #5 (dedupe `self.locationMan = CLLocationManager()` at `Municipal.swift:127` + `:169` — line numbers re-verified 2026-08-07, previously recorded as 122/160) remain not started, both deferrable to post-launch.
**Validation:** Working tree only — **not committed**. New file `Municipal+Lifecycle.swift` is untracked; `hootowlApp.swift`, `Mu1Base+Ext.swift`, `Mu1Proto.swift` modified. Manual test plan before commit:
- Background for 30s → foreground → counts refresh visibly (immediate fetch fires).
- Lock → unlock quickly → no thrash, no torn-down state.
- Tap an alert / pull down Notification Center (`.inactive` fires) → nothing tears down.
- App switcher → return → GPS + timers resume.
- Force-quit + relaunch → clean cold-start path (no scenePhase fires; Phase 2 cache seeds).

See [[battery]] partition plan; supersedes [[battery#2026-06-24--phase-3-pre-implementation-brief-asked-jim-awaiting-answers]].

## 2026-06-24 — Disk cache for cold-launch / jettison recovery (Phase 2 — Layer B1)
**Decision:** Persist the latest user location and per-municipality `MncplParkAvPack` snapshot to `Library/Caches/hootowl-snapshot.json`. On Municipal init (before `wireCyclops()`), seed the in-memory `parkAvPack` dict and `userLoc2dVbj` from cache if the snapshot is < 24h old. Phase 2 of the battery investigation partition plan; entirely additive (no UI change, no behavior change for warm-starts).
**Why:** Phase 1b fixed warm switches (state survives view re-mount). But cold launches and post-jettison resumes still show empty cells because `parkAvPack` starts empty and the first availability fetch takes ≥1s. With cache, the user sees real numbers immediately; fresh data fades in seconds later. Foundation for Phase 3's `.active` re-read story.
**Alternatives considered:**
- `@AppStorage` / UserDefaults — rejected. Apple discourages larger blobs (parkAvPack can be 10-50KB per municipality); semantically wrong (this is regenerable cache, not preferences).
- `Library/Application Support/` — rejected for now. Survives iOS purges under storage pressure, but the data is regenerable and a parking app on a low-storage device has bigger problems than a re-fetch.
- Cache `actParkInfos` (static daily data) too — deferred. Large, changes rarely, daily timer re-fetches on next foreground tick. Separate decision.
- Write only on `.background` — rejected. Simpler to write on every update (one small write per minute); survives crashes; cost is negligible.
- Stale threshold of 1h / 7d instead of 24h — 24h chosen per Jim's call. Aligns with "user opens HootOwl ~once a day" intuition; tunable later if numbers feel stale or refreshes feel wasteful.
- Staleness badge UI — deferred per Jim's call. Cache infrastructure ships clean; badge ships later once Jim has felt the actual age distribution in real use.
**Implementation:**
- **New file** `hootowl/Municipalities/framework/Municipal+Cache.swift` — `wireCacheAndSeed()` (called from Municipal.init), `noteAvailabilityChanged()` (hook for actMinutely), `wireLocationPersistence()` (throttled 30s userLoc2dVbj sink), `writeSnapshot()`, `seedFromCache()`, `cacheFileURL()`. Plus `CachedSnapshot` + `CachedLocation` envelope types.
- `hootowl/Municipalities/framework/ParkAvailv02.swift` — added `Codable` to the `MncplParkItemAvail` and `MncplParkAvPack` struct declarations directly. Originally written as one-line empty extensions in `Municipal+Cache.swift`, which Xcode rejected: Swift only auto-synthesizes `Codable` when the conformance is declared in the same file as the type. Corrected 2026-06-24 in response to Jim's first compile pass. All members were already primitive Codable types, so no further work needed.
- `hootowl/Municipalities/framework/Municipal.swift:110` — `actMinutely(p0:)` ends with `noteAvailabilityChanged()` to persist on every availability update.
- `hootowl/Municipalities/framework/Municipal.swift:131` — init calls `wireCacheAndSeed()` *before* `wireCyclops()` so the cyclops Combine pipeline sees the seeded data on its first refresh.
- Disk format example: `{ "written": ..., "location": { "lat": ..., "lng": ..., "captured": ... }, "packs": [ { "converted": ..., "published": ..., "municipal": "tpe", "items": [{"parkId": ..., "cars": ..., "chargers": ...}, ...] }, ... ] }`. Written via `Data.write(to:options:.atomic)` to avoid torn-file reads.
- `cacheMaxAge: TimeInterval = 24 * 60 * 60`. Stale snapshots are silently discarded (logged at `.info`).
- `locationWriteThrottle: TimeInterval = 30`. The userLoc2dVbj sink uses Combine's `.throttle(for:scheduler:latest:)` to coalesce rapid GPS updates into one write per ~30s.
**Defer-list:**
- Staleness badge UI (`MncplCyclopsScreen` infoBar augmentation, `MncplAllScreen` row badging) — separate change, requires Jim's visual call + Localizable.xcstrings entries.
- `actParkInfos` (static daily data) caching — separate decision.
- On-`.active` re-read trigger — slots into Phase 3 (`scenePhase` handler). Currently the seed only happens at init (cold launch).
**Validation:** Working tree only, not committed. Pre-existing SourceKit index noise unchanged; the new file inherits the same `Cannot find type 'MncplParkItemAvail' / 'MncplParkAvPack' / 'Municipal' in scope` noise that all Municipal-area edits trigger this session, and downstream `Codable conformance` diagnostics are caused by those misses (not real issues). Manual test plan before commit:
- Cold launch with cached data present: verify counts appear immediately (no flash of empty) and refresh from network shortly after.
- Cold launch with no cache file: verify silent no-op, then normal first-fetch flow.
- Set system clock forward >24h, relaunch: verify cache is treated as stale (no seed), then normal first-fetch flow.
- Move the device significantly between launches: verify last cached location is used briefly until GPS gives a fresh fix.
- Pin/unpin during use: verify cache is written on next `actMinutely` tick (not lost on next launch).

See [[battery]] partition plan for context.

## 2026-06-17 — Cyclops state lifted to Municipal singleton (Phase 1b — Layer A)
**Decision:** Move `cyclopsMod`, `availableTime`, and `watchList` from `MncplCyclopsScreen`'s `@State` onto the `Municipal` `@Observable` singleton. `MncplCyclopsScreen` becomes a thin view that reads from `municipal.*` via `@Bindable` and pushes watchlist edits through `municipal.setWatchList(_:)`. This is Phase 1b of the battery investigation partition plan.
**Why:** The pre-fix `MncplCyclopsScreen` held all display state in `@State`, including the trail-bearing `cyclopsMod`. SwiftUI loses view identity when the host re-renders — `AppTabView` hosts tabs via dynamic `ForEach(AppScreen.sorted(subTier:))` and an auto-hide tab bar that re-renders body every 5s — wiping `@State` to defaults. The result was the user-visible "screen goes empty on quick switch out/in" bug. Lifting display state to the singleton eliminates the dependency on view identity entirely. Background: [[swiftui-state-and-identity]] in the patterns vault.
**Alternatives considered:**
- New `@Observable CyclopsBuilder` class injected separately — rejected per Jim's call: keeping it on `Municipal` is one fewer file, one fewer environment injection, and the cyclops concerns are already coupled to Municipal's data flow.
- Leave `watchList` on the view (`@AppStorage`-backed already survives @State reset) — rejected per Jim's call: consolidate the source of truth on Municipal even though it doesn't strictly need to move. Cleaner data flow and simpler future cache logic in Phase 2.
- Refactor `MncplAllScreen` at the same time — deferred. MncplAllScreen doesn't have the bug (it reads `municipal.actParkInfos` / `parkAvPack` directly). Its existing `@AppStorage saveWatchList` write pattern routes through UserDefaults, which Municipal now observes — so cross-screen pin/unpin keeps working without modification.
**Implementation:**
- **New file** `hootowl/Municipalities/framework/Municipal+Cyclops.swift` — `wireCyclops()` (called from Municipal init), `refreshCyclops()`, `setWatchList(_:)`, `loadWatchListFromStorage()`, `reloadWatchListIfChanged()`. Subscriptions stored in the existing `Municipal.cancelBag`. UserDefaults observed via `NotificationCenter.default.publisher(for: UserDefaults.didChangeNotification)` so writes from any screen flow into Municipal.
- `hootowl/Municipalities/framework/Municipal.swift:76-79` — added 3 stored properties: `cyclopsMod: CyclopsModel = .Zero`, `availableTime: Date? = nil`, `watchList: [String] = []`.
- `hootowl/Municipalities/framework/Municipal.swift:130` — added `wireCyclops()` call at the end of init.
- `hootowl/Municipalities/UI/MncplCyclopsScreen.swift` — rewritten. Removed `@State cyclopsMod`, `@State watchList`, `@State availableTime`, `@State cancellables`, `wire()`, `unwire()`, `loadWatchList()`, `refreshCyclops()`. Body reads `municipal.*` directly. `@Bindable var bindable = municipal` for `CyclopsView`'s `@Binding<CyclopsItem>` requirement. Reorder sheet extracted to `fileprivate struct ReorderSheet` with a local mutable list + push-on-edit via `municipal.setWatchList()`.
- `MncplAllScreen.swift` — unchanged.
**Validation:** Working tree only, not committed. Pre-existing SourceKit index noise unchanged; none of the diagnostics reference the new code. Manual test plan to run before commit:
- Open Cyclops with at least one pin → wait for parking counts to load.
- Switch to another tab → return within 5 min → counts should still be visible (the bug).
- Switch to another tab → wait > 5s (auto-hide tab bar trigger) → return → counts should still be visible.
- Background the app → return after a minute → counts should still be visible.
- Reorder sheet: move and delete should still persist across sessions.
- `MncplAllScreen` swipe-to-pin/unpin should still work, and the change should reflect in Cyclops immediately (Municipal observes UserDefaults).

See [[battery]] partition plan and [[swiftui-state-and-identity]] for the underlying SwiftUI behavior.

## 2026-06-15 — Drop Always-auth escalation + Info.plist cleanup
**Decision:** Stop auto-escalating from `.authorizedWhenInUse` to `requestAlwaysAuthorization()` on iOS, and remove the misleading `NSLocationAlwaysAndWhenInUseUsageDescription` key from `Info.plist`. Pre-release pick **#9** from [[battery#sorted-shortlist-low-hanging-fruit-first]].
**Why:** The escalation was triggering a second iOS dialog asking for Always-permission, but the app declares no `UIBackgroundModes` so Always provided zero actual background capability. The escalation was net-negative: misleading UX + App Store review risk (Apple flags apps that ask for Always without legitimate background usage). The Info.plist string further promised "background alerts" that the code never delivered. With escalation removed and the key gone, the app asks for `WhenInUse` only — honest, minimum-necessary permission.
**Alternatives considered:**
- Keep the key but rewrite the string to match reality — rejected. If the key exists, Apple may still surface the Always prompt path or scrutinize it at review. Cleaner to remove entirely.
- Also touch the macOS branch (relax `locAuthorized` to accept WhenInUse on macOS, then drop macOS escalation) — partly taken on 2026-06-16 by Jim: macOS `locAuthorized` (`Municipal+Loc.swift:53-56`) now accepts `.authorizedAlways || .authorizedWhenInUse`, matching iOS. The platform split (`#if os(iOS) / #elseif os(macOS)`) is preserved deliberately because `.authorizedWhenInUse` has historical macOS-availability complaints in Xcode — see [[feedback-clauthorization-platform-split]]. **macOS still escalates** (lines 38-39, 83-84) — dropping that is a follow-up candidate since the escalation is no longer load-bearing for `locAuthorized`, but it isn't actively harmful and was kept out of #9's scope.
**Implementation:**
- `hootowl/Municipalities/framework/Municipal+Loc.swift:34-37` — `handleAuthChange` case `.authorizedWhenInUse` wrapped in `#if os(iOS)`: iOS logs only, macOS still calls `requestAlwaysAuthorization()`.
- `hootowl/Municipalities/framework/Municipal+Loc.swift:75-78` — `requestLocationPermission` case `.authorizedWhenInUse` wrapped the same way.
- `hootowl/Municipalities/framework/Municipal+Loc.swift:79-80` — `case .authorizedAlways: fatalError("alreadyAlways")` replaced with a log. Latent crash if the user granted Always via Settings while the guard at line 66 raced; now a no-op log.
- `hootowl/Info.plist:7-8` — `NSLocationAlwaysAndWhenInUseUsageDescription` key + string removed.
**Flagged-then-resolved:**
- `hootowl/Municipalities/Nbs/NbsObsM+LocDel.swift:44` — was flagged on 2026-06-15 (`locMan.requestAlwaysAuthorization()` called directly from any auth state, with `locMan` storage commented out at `NbsObsM.swift:50`, suggesting dead code). Jim staged the file for deletion on 2026-06-16, validating the read. No remaining iOS `requestAlwaysAuthorization` call sites in the active codebase.
**Validation:** Working tree only, not yet committed. Manual test plan when verifying: launch app fresh on iOS → grant WhenInUse → confirm no second "Always" prompt appears.

See [[battery]] for the full investigation.

## 2026-06-13 — Add tolerance to Timer.publish (10% of interval)
**Decision:** Add `tolerance: <interval> * 0.1` to all active `Timer.publish` call sites that didn't already have it. Pre-release pick **#6** from [[battery#sorted-shortlist-low-hanging-fruit-first]].
**Why:** A non-zero tolerance on `Timer.publish` lets iOS coalesce timer fires with other apps' wake-ups, reducing CPU wake-ups and improving battery globally. Apple's documented recommendation is ~10% of the interval — small enough to be invisible UX-wise, large enough for meaningful coalescing. Effectively free win.
**Alternatives considered:**
- Fixed `tolerance: 2` to match the existing precedent in `TpeTrailObs.swift:112` — rejected. Fixed tolerance is fine for short intervals but wastes coalescing opportunity for the daily timer (interval up to 21600s = 6h). `interval * 0.1` scales naturally across the full range.
- Higher tolerance (e.g. 25%) — would coalesce harder but starts to feel unreliable. 10% is the documented sweet spot.
**Impact:**
- `hootowl/Municipalities/framework/Mu1Base+Ext.swift:66` — daily timer (interval 5s–21600s depending on `timerDailySoon`)
- `hootowl/Municipalities/framework/Mu1Base+Ext.swift:285` — minutely timer
- `hootowl/ViewModel/CyclopsObs.swift:42` — cyclops watch timer
- `hootowl/Municipalities/Zone2/SourceBase.swift:294` — zone retriever timer
- `hootowl/iAp/Receipe/ReceiptObs.swift:247` — StoreKit receipt retry timer
- Sites originally "left as-is" or "skipped" were all deleted in Jim's 2026-06-15 cleanup wave (so the leave-alone decision became moot via deletion): `ViewModel/TpeTrailObs.swift` (had `tolerance: 2`), `UI/Cyclops/deprecated/CyclopsScreen.swift` (deprecated, had `tolerance: 2`), `kitchens/ZoneRetrivers/zz_Ntpc_b08_ob.swift` (the `zz_` candidate I'd flagged for Jim's call).
**Status:** Functionally complete as of 2026-06-15. All 5 surviving `Timer.publish` sites have `tolerance: <interval> * 0.1`, no remaining ambiguous cases.
**Validation:** Committed in `837cbef` on 2026-06-15. No diagnostics raised on the edited lines.

See [[battery]] for the full investigation and the ranked option list.

## 2026-06-12 — GPS accuracy Best → HundredMeters
**Decision:** Change `desiredAccuracy` from `kCLLocationAccuracyBest` to `kCLLocationAccuracyHundredMeters` at all 5 active `CLLocationManager` configuration sites. This is pre-release pick **#1** from [[battery#sorted-shortlist-low-hanging-fruit-first]].
**Why:** Best-accuracy GPS is the single most expensive thing the app does — HundredMeters is roughly an order of magnitude cheaper. A parking-search app does not need sub-100m precision; `distanceFilter = 100` was already in place, so the existing UX expectation is already 100m-scale.
**Alternatives considered:**
- Keep Best on one or more screens that genuinely need it (e.g. turn-by-turn-ish navigation) — rejected on inspection; none of the 5 sites had surrounding context suggesting Best was load-bearing.
- `kCLLocationAccuracyNearestTenMeters` instead — overkill for parking search and would lose most of the battery savings.
**Impact (after 2026-06-13 cleanup reconciliation):**
- `hootowl/Municipalities/framework/Municipal.swift:163` — sole surviving site, now `kCLLocationAccuracyHundredMeters` with a brief inline rationale comment.
- 4 other originally-edited files were deleted by Jim's 2026-06-13 Obs-framework dedup cleanup (so the edits became moot via deletion): `Municipalities/Obs/MunicipalObs.swift`, `Municipalities/Nbs/NbsObs0.swift`, `kitchens/nearBySearch/NbsObs.swift`, `UI/Map/MyLocationObs.swift`. The deprecated `zzz/grog01.swift` (skipped during the edit) was removed in the same cleanup.
**Status:** Functionally complete as of 2026-06-13. Single live `desiredAccuracy` site, already correct. No further code change needed for #1.
**Side effect:** Active iOS `CLLocationManager()` instance count dropped 5 → 2 — partially pre-completes #5. The 2 remaining are both `self.locationMan = …` re-assignments in `Municipal.swift` at lines 122 and 160; likely 1-line dedupe.
**Validation:** Committed in `837cbef` on 2026-06-15 alongside the #6 edits and Jim's 2026-06-13/15 cleanup waves. Pre-existing SourceKit index noise unchanged; none of the diagnostics reference these lines or `CLLocationManager`.

See [[battery]] for the full investigation and the ranked option list this came from.

## 2026-06-10 — Disambiguate colliding district names by nearest user location
**Decision:** When `AddressSearchObs.normalized(_:)` is extended past Taipei + New Taipei, resolve 區-name collisions by picking the candidate city whose centroid (or nearest loaded `MncplParkItem`) is closest to the user's current location — not by first-match-wins ordering. This promotes option (c) in [[swift-patterns#taiwan-address-pre-normalization]] from "one of three" to the chosen rule.
**Why:** HootOwl is a "what parking is near me" app — the user's location is almost always available and is the strongest disambiguation signal. The "user searching a far destination" failure mode is uncommon here and is already covered by the 市/縣 escape hatch.
**Alternatives considered:**
- First-match-wins ordering — rejected, silently wrong for shared districts.
- Remove colliding names from all Sets to force loud failure — rejected, punishes the common case to handle the rare one.
- `completer.region.center` biasing only — covers typeahead but not the `CLGeocoder` fallback path; explicit nearest-city choice covers both.
**Required fallbacks:**
- Location unavailable (first launch, permission denied, indoors with no fix): return the query unchanged so the geocoder fails loud and the user is prompted to type 市. Do NOT default to a first-match guess — that recreates the original bug.
- Border-zone correctness (e.g. southern 基隆 vs 台北): rank by nearest-known-parking-lot distance using `MncplParkItem` coordinates when lot data is loaded; centroid distance can flip the wrong way near city lines.
- Query already contains 市/縣: skip normalization entirely (current behavior preserved — `台中市信義區` always routes to Taichung).
**Impact (when implemented — not done yet, code change is deferred):**
- `hootowl/Municipalities/Nbs/AddressSearchObs.swift` — `normalized(_:)` switches from ordered `Set<String>` checks to a `[district: [MunicipalEnum]]` lookup + distance ranking. Needs read access to `MyLocationObs.clLoc.location` (or equivalent) at normalization time.
- The MARK warning block in `AddressSearchObs.swift` should be rewritten to describe the chosen rule, not the three-option menu.

See [[bugs#2026-06-09-district-prefixed-taiwan-addresses-silently-dropped-by-apple-geocoder]] and [[swift-patterns#taiwan-address-pre-normalization]].

## 2026-06-09 — Taiwan address normalization for Apple geocoder
**Decision:** Before passing user-typed Taiwan addresses to `MKLocalSearchCompleter` or `CLGeocoder`, run them through `AddressSearchObs.normalized(_:)`, which prepends `台北市` / `新北市` when the query starts with a known 區 and contains no 市/縣 marker. The search bar still shows the original user input.
**Why:** Apple's geocoder returns nothing for Taiwan addresses that lead with a 區 only (e.g. `北投區中央北路2段350巷66號`). The same address resolves cleanly with the city prepended. This is a quiet failure mode — users get an empty result and no signal that they need to add the city.
**Alternatives considered:**
- Show an error/hint asking users to add 市/縣 — rejected, worse UX than silently normalizing.
- Use `completer.region` bias only — insufficient on its own; geocoder still returns nothing without the prefix.
**Impact:**
- `hootowl/Municipalities/Nbs/AddressSearchObs.swift` — `taipeiDistricts`, `newTaipeiDistricts`, `normalized(_:)`, `query.didSet`.
- `hootowl/Municipalities/Nbs/NbsScreen.swift` — `geocodeAndSearch` passes `normalized(query)` to `CLGeocoder().geocodeAddressString(_:in:)`.

See [[swift-patterns#taiwan-address-pre-normalization]] for the collision trap when adding more cities.
