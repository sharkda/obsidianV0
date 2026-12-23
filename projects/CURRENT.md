# Current Project Context

**HootOwl / Find Parking TW**: an iOS SwiftUI app showing live parking for Taipei and New Taipei City. Heading for **GM 1.0**.

> [!info] This note is current state only. **Replace it, don't append to it.**
> What happened before lives in the dated session notes and in [[CURRENT-log-to-2026-11-04]]. Upkeep rules: [[working-agreements#Vault upkeep]].

*Last updated 2026-12-23.*

## Where things stand

- **App repo:** `main` = `origin/main` = `2e33f21`. **Uncommitted: Jim's build bump 5 → 6** in `project.pbxproj`, left for his archive. **Submit a build from `2e33f21` or later (R-01):** earlier builds show Taipei frozen (fixed `3c10dbe`) and don't return after purchase (`0dd60ac`), which the reviewer notes promise.
- **Subscription in ASC:** monthly, NT$30, 2-month free trial. Review screenshot and notes filled 12-23 ([[app-store-connect]] §3.6). Xcode now runs the synced `hootowl.storekit`; the old second file is gone. → [[bugs]]
- **Jim is filling App Store Connect.** Done: R-06 territories (12), R-07 age rating, compliance, tax categories (defaults), subscription review info. **Unconfirmed:** App Privacy published and price set (R-09), which blocked "Add for Review" on 12-16.
- **Untested:** return-to-previous-screen after a purchase (simulator or sandbox). Renewal date now locale-aware.
- **Open, triage for 1.0:** DestinationBar does not refresh when a location fix arrives. → [[bugs]]
- **TDX plan for more cities:** [[tdx-multicity]]. The TDX secret is still in the shipping app.
- **Toolchain:** Xcode 27.2; use `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`. Claude Code 2.1.345.

## Next, for Claude

1. **Test return-after-purchase** in the simulator from all three entry points (toolbar sheet, Subscribe tab, Cyclops link).
2. **DestinationBar refresh bug:** fix or defer, Jim decides.
3. **TDX secret in the shipping app:** remove from the target or rotate, Jim decides ([[tdx-multicity]]).
4. **E-03:** why `TpeParkDescInfo.json` is missing from the iOS bundle.
5. **C2:** the feed-shape detector. **Overdue:** re-check [[data-sources]].
6. **Weekly vault routine:** create it once Jim installs the Claude GitHub app on both repos.

## Where to look

| Question | Note |
|---|---|
| What do I (Jim) have to do? | [[jim-actions]] |
| What ships in 1.0 / 1.1 / 1.2+? Every open ID | [[release-plan]] |
| What happened last session? | [[2026-12-23]] |
| Which note answers which question? | [[INDEX]] |
| New machine, or how we work? | [[working-agreements]] |
| Why did we decide X? Known bugs? | [[decisions]] · [[bugs]] |
