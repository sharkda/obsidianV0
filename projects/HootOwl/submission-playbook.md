# App Store submission playbook

**Purpose:** getting 1.0 through App Store Connect took weeks of back and forth. This note is the shortcut for next time: what to do, in order, and every error we hit with its fix.
**Updated 2026-12-24.** All the text to paste lives in [[app-store-connect]]. This note covers the order to do things in and the errors we hit.

> [!tip] For an update (1.1, 1.2, and so on), jump to **§6, the short path**. Most of the 1.0 pain was one-time setup that never comes back.

---

## 1. Before archiving: checks in the code (Claude does these)

These are the problems that only show up **after** upload, from Apple's processing or from the reviewer. Check all of them before every archive:

- [ ] **Build number bumped.** `CURRENT_PROJECT_VERSION` in both hootowl configs. ASC never accepts the same build number twice, not even after a rejection.
- [ ] **Privacy manifest valid** (`hootowl/PrivacyInfo.xcprivacy`, reasoning in `PrivacyInfo.README.md`):
  - `NSPrivacyTracking` **true requires at least one** `NSPrivacyTrackingDomains` entry. We keep it **false + empty** (AdMob's own manifest declares its tracking). → ITMS-91064, build 6.
  - `plutil -lint`, and keep the file ASCII-only with no comments.
  - Re-audit "required reason" APIs if a dependency was added.
- [ ] **The scheme's StoreKit file** is the ASC-synced `hootowl.storekit`. If it points anywhere else, the paywall shows the wrong price, and so does any screenshot you take of it. → [[bugs]] 2026-12-23
- [ ] **Anything the reviewer notes promise is in this build** (e.g. "returns to the screen you came from" needed `0dd60ac`).
- [ ] `NSUserTrackingUsageDescription` present means ASC App Privacy **must** say tracking = Yes (§3, App Privacy).
- [ ] `ITSAppUsesNonExemptEncryption = NO` is set, so the export compliance question never comes up.
- [ ] Release build succeeds: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild … -configuration Release`. Then check the built `.app`: `plutil -p …/PrivacyInfo.xcprivacy` and `CFBundleVersion`.
- [ ] Commit and push, and note in the commit which build number is being archived.

## 2. Archive and upload (Jim, in Xcode)

1. Product → **Archive** → Distribute App → App Store Connect → Upload.
2. Wait for **processing**, usually 10–30 minutes. The build appears under TestFlight → iOS Builds as "Validated".
3. App Store tab → version → **Build** section → add the build (or swap out the old one).

## 3. One-time setup in App Store Connect (done for 1.0, just check it on updates)

Each item that blocked **"Add for Review"**, with the answer we gave:

| Where (ASC) | Answer | Copy / detail |
|---|---|---|
| App Information → **Privacy Policy URL** | `https://jimhsuyc.wixsite.com/tataro/privacy-policy` | Paste with **no leading space** (cost a round trip 10-08). [[app-store-connect]] §2.6 |
| Version → Support URL / Marketing URL | per localisation, **en and zh-Hant** | §2.6 |
| Version → **Description: EULA link** | Required when there is an auto-renewable subscription, in **every** localisation | §2.3 / §2.5 end block |
| **App Privacy** → data types | AdMob only: Device ID, Advertising Data, Product Interaction, Coarse Location, Crash Data, Performance Data. Device ID + Advertising Data = **linked + tracking**; the rest neither | Part 5. Publish it; editing the Privacy Policy URL is a separate Edit button |
| **Pricing and Availability** | Price **Free**, base country Taiwan; **12 territories** (no China mainland) | [[jim-actions]] R-06 |
| **Age Ratings** | 4+. Advertising = Yes. **Location Sharing = No, Dating = No** (questions added late 2026, required for new apps) | §2.6 |
| **App Compliance** | DSA trader set. China's Security Assessment / AIGC rows vanish once China is unticked | §2.6 |
| **Tax category** | App: App Store software. Subscription: Match to parent app | defaults |
| Categories | Navigation primary, Travel secondary | §2.6 |
| **Primary language** | English. A switch to 繁體中文 was refused ("required screenshots for each version") and the cause was never found. Retry after launch: check Media Manager's **iPad** tab and the sidebar for other platforms | [[decisions]] 2026-12-24 |
| Screenshots | Media Manager: iPhone **6.1"/6.3" medium display (1206 × 2622) is the Required slot**, not 6.9" | [[screenshots]] |
| App Review Information | reviewer notes + **demo video link** https://youtube.com/shorts/klLKYlGU-2E | §3.4 / §3.5 |
| **Subscription (sub0)** → Review Information | paywall screenshot from the correct StoreKit file, plus review notes | §3.6 |

## 4. Submit

1. Version page → **Add for Review**. If it says "Unable to Add for Review", every line it lists is a row in §3.
2. **Draft Submissions:** check that the version **and** the subscription group + `sub0` are all in it. A first subscription has to go together with an app version.
3. **Version Release:** automatic, or manual if you want to pick the launch day. Decide before you submit.
4. Submit. **1.0 timing:** submitted 10:26, rejected about 13:45 the same day.

## 5. When it's rejected

- **The reason arrives by email** ("App Store Connect: … issues with a recent submission"). The submission page shows only "Rejected" and the 1.0 (6) link opens build metadata, so **check your email first**. Processing errors (ITMS-xxxxx) only come by email. Guideline rejections also appear in ASC with a Reply box.
- Items show "Ready for Review" if only the version was rejected: **leave them alone**. They go through with the resubmission.
- **Don't press Cancel Submission.** It pulls the subscription items out too.
- Fix → new build (§1–2) → the version's **Edit** link → swap the build → **Resubmit to App Review**.

## 6. The short path for updates (1.1 onward)

1. §1 code checks (build number, privacy manifest, StoreKit file, reviewer-note claims).
2. ASC: **+ Version**, fill **What's New** (en + zh-Hant), screenshots only if the UI changed.
3. Archive → upload → attach build (§2).
4. Re-check App Privacy **only if** a dependency or data flow changed. Check Age Ratings only if Apple added questions (it shows a banner).
5. Add for Review → Submit. New in-app purchases go into the same submission.

## 7. Errors we hit: message, cause, fix

| Message | Cause | Fix |
|---|---|---|
| *Guideline 3.1.2: … does not include a functional link to the Terms of Use (EULA) in the app metadata* | Description had no EULA link (the in-app link doesn't count) | Add the EULA + Privacy links at the end of the Description in **every** localisation. Metadata only, no new build. 2026-12-25 |
| *ITMS-91064: Invalid tracking information… NSPrivacyTracking must be true if NSPrivacyTrackingDomains isn't empty* | Manifest had tracking **true** + **empty** domains (the email words the rule backwards) | Tracking **false**, domains empty. `6a869aa`, build 7 |
| *The URL is formatted incorrectly* | Leading space in the paste | Paste each URL on its own line |
| *Unable to Add for Review: … NSUserTrackingUsageDescription … tracking* | Binary asks for ATT, but App Privacy said no tracking | App Privacy: Device ID + Advertising Data = tracking |
| *Unable to Add for Review: price tier / Privacy Policy URL* | Not set | Pricing → Free; App Privacy → Privacy Policy → Edit |
| *Primary Locale couldn't be saved… required screenshots for each version in this language* | Unknown (zh-Hant screenshots were in the Required slot) | Kept English; retry post-launch |
| Paywall / review screenshot shows the wrong price | Scheme's StoreKit file was stale | Point the scheme at `hootowl.storekit` |

## 8. 1.0 timeline, for estimating next time

- 09-08 privacy manifest + ATT · 10-06 to 10-09 listing copy, URLs, App Privacy walkthrough · 12-01 Compliance + Age Ratings · 12-16 build 6 upload; "Unable to Add" blockers · 12-23 subscription review info, StoreKit fix · **12-24 submitted 10:26 → rejected (ITMS-91064) → build 7 → rejected 12-25 (3.1.2: no EULA link in the description) → description fixed.**
- Sessions: [[2026-12-23]] and earlier in `sessions/` and `archive/sessions/`.
