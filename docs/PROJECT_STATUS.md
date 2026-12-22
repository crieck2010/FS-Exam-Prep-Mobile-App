# Benchmark Prep FS: Project Status

## What this app is

Benchmark Prep FS is a native Kotlin and Jetpack Compose Android study app for the NCEES Fundamentals of Surveying (FS) exam. It is the first app in the Benchmark Prep family (build order: FS, then PS, FE, PE, then state-specific PLS apps).

- Repository: `crieck2010/FS-Exam-Prep-Mobile-App`
- Public developer name: Benchmark Test Prep
- Contact email: `benchmark.test.prep@gmail.com`
- Permanent `applicationId`: `com.crieck.prep.fs` (source namespace stays `com.example`)
- Android SDK targets: `targetSdk` / `compileSdk` 36, `minSdk` 24, zero declared manifest permissions
- Design system: Style C "Calm Pro" (lead mode light, accent `#0F766E`, Roboto UI, Noto Serif headings/empty states, no shadows or gradients)
- Privacy policy (live): `https://crieck2010.github.io/FS-Exam-Prep-Mobile-App/privacy.html` (effective 2026-10-24)

## Disclaimer

Independent study tool. Not affiliated with or endorsed by NCEES. All questions are original practice material.

(Note: This verbatim wording is Variant 1 from Governing Spec Section 1, reaffirmed by ruling A10 and item C1 on 2026-12-21. Any separate NCEES mark-attribution wording check is deferred to M3 Play listing prep.)

## Current pre-launch status

- App version: `v0.9.2` / `versionCode 4`. Last code push was `2026-10-24 ET` (`2026-10-25T00:37:58Z` UTC, commit `0c7205e`). Repository HEAD is `848c3c7` (`2026-12-22T03:01:27Z` UTC, `2026-12-21 ET`, message "Add README and proprietary LICENSE").
- Google Play Console: Personal developer account approved and identity verified (`2026-10-29`, Charlie Rieck's report). No Play Console app entry exists yet, and no signed AAB has been built yet.
- Commercial launch: Held until after May 2027 (Decision D4). Near-term work is testing-track readiness and list-building only.
- Current next milestone: M1 (`v0.9.3` tester-truth pass), not started.

## Milestone road (M1 to M5)

Only one milestone is active at a time. Signing, Play Console actions, device smoke tests, and external sends are Charlie-manual steps.

- M1 (v0.9.3 tester-truth pass): Fix the 7 findings from the 2026-10-29 code review and bump to `v0.9.3` / `versionCode 5`. Gate: fresh-clone audit passes with bank SHA-256 unchanged, zero pass/fail verdict strings, difficulty filter consumed, zero seeded-progress paths, do-not-touch list respected, version `0.9.3` / `versionCode 5`, and item 6 option reported.
- M1.5 (draft in Governing Spec v1.1.0, timing vs. M4 open): Implement Option F blueprint-weighted mock sampling (A1) and engine collision guard (A6) once the T7 spec sheet is approved. Gate: audit against the frozen T7 spec sheet passes, builder-reported sampling-tolerance unit test result is recorded, and bank SHA-256 stays unchanged.
- M2 (Signed build and device pass, Charlie-manual): Build signed release AAB/APK with the existing upload keystore, verify certificate fingerprint, run phone smoke checks S1 to S12, and capture 5 listing screenshots. Gate: fingerprint matches password-manager record, phone checklist passes, and 5 screenshots are captured.
- M3 (Play Console setup and internal track, Charlie-manual): Create the app entry, attach live privacy policy, complete Data safety/content rating/store listing, upload the verified AAB to Internal testing, and read the pre-launch report. Gate: internal release is live and pre-launch report is clean of crashes.
- M4 (Closed test, production prerequisite): Run a closed test with transparent tester copy ("14 active days (plus a 1 to 2 day wrap-up window)" per ruling A29) targeting 15 to 16 confirmed opt-ins from up to 22 to 25 invites (ruling A23). Gate: 14 consecutive completed days with at least 12 testers opted in throughout (confirmed in Play Console) and feedback triaged.
- M5 (Production access and monetization build): Apply for production access, then implement Play Billing and web checkout for the launch catalog of one product ($49 non-renewing FS pass, ruling A17), .edu discount redemption, and FS-only vector icons (ruling A21). Gate: production access granted and billing verified end-to-end on the internal track before any public release.

## Locked decisions

- Guest-first (2026-10-22): v1 ships with no accounts and nothing gated. Optional one-tap Sign in with Google is a later phase only if testers ask. Never an email+password gate.
- No data collected / local-only: No networking, no Firebase, no analytics, zero declared permissions, and study progress excluded from Android cloud backup (ruling A12, 2026-12-21). The Data safety position "No data collected / No data shared" must remain true by construction.
- Question bank (locked): `banks/bank-seed-20261026.json`, seed `20261026`, 1,143 validated questions, schema v1, 909,289 bytes, SHA-256 `e16e1080b55514e72af520c7b8f2ab0faf2b9491fd3d7b81b8acdd3de8b14030`. Difficulty mix: 414 / 679 / 50 (levels 1 / 2 / 3). Any change to the bank file requires a dedicated bank milestone with its own validation note.
- Engine source of truth: The question bank is generated by the stdlib-only Python package `fs_quiz` in the monorepo `crieck2010/ncees-exam-prep` at `engine/src/fs_quiz`. The Android app is a consumer only and never becomes the source of truth for questions.
- No pass/fail verdicts: NCEES publishes no universal raw-score passing cutoff for the FS exam. The app must never display pass/fail verdict language for practice or mock scores.
- Launch pricing and timing (D1, D4, D5, A16, A17): Commercial launch is held until after May 2027. At v1.0.0 launch, the catalog is the single $49 non-renewing FS pass (about 5 months); the $19.99 founding monthly is deferred to v1.1.0. Verified `.edu` buyers receive $10 off passes and bundles at web checkout only (manual re-issues capped at 1 replacement per verified `.edu` email per 6 months).
