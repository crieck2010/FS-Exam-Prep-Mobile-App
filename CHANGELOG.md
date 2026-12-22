# Changelog

All notable changes to the Benchmark Prep FS Android app (`crieck2010/FS-Exam-Prep-Mobile-App`, `applicationId: com.crieck.prep.fs`) are documented in this file.

## [Unreleased]

### Planned (M1: v0.9.3 / versionCode 5, not started)
- Tester-truth pass addressing the 7 findings from the 2026-10-29 code review of `0c7205e`: remove seeded fake progress on fresh installs, remove the invented 70% passing verdict, derive strengths and focus feedback from real per-domain stats, make the difficulty selector filter questions, preserve domain in domain-quiz history and review, resolve spaced-review honesty (implement minimal 1-day/3-day queue or rename to adaptive review), and exclude study progress from Android cloud backup (settled by ruling A12 on 2026-12-21).

### Repository documentation - 2026-12-21 ET (commit `848c3c7`)
- Added `README` and proprietary `LICENSE` files on `2026-12-21 ET` (`2026-12-22T03:01:27Z`, commit `848c3c7`, message "Add README and proprietary LICENSE").
- The `LICENSE` records the software and question bank as proprietary, all rights reserved. The `README` documents the app at `v0.9.2` with 1,143 questions.

## [0.9.2] - 2026-10-24 ET (commit `0c7205e`)

- `versionName`: `0.9.2`
- `versionCode`: `4`
- Commit `0c7205e` (`0c7205e9b8fed4f5b87220fe8eb2160d82034ea1`), dated `2026-10-25T00:37:58Z` (`2026-10-24 ET`). Commit message: "Bump version to 0.9.2" and "Integrate expanded question bank (1143 questions)".
- `app/build.gradle.kts` confirms `versionName 0.9.2` and `versionCode 4`.

### Changed
- Swapped the bundled question bank from `bank-seed-20261021.json` (480 questions) to `banks/bank-seed-20261026.json` (1,143 questions, schema v1, seed `20261026`, 909,289 bytes, SHA-256 `e16e1080b55514e72af520c7b8f2ab0faf2b9491fd3d7b81b8acdd3de8b14030`). Audited PASS on `2026-10-24` (commit `0c7205e`).
- Per-domain question counts: `survey-computations` 300, `boundary-law-and-real-property` 174, `surveying-processes-and-methods` 164, `applied-math-statistics` 148, `mapping-processes-and-methods` 134, `surveying-principles-geodesy` 116, `business-concepts-ethics` 107. Difficulty mix: 414 / 679 / 50 (levels 1 / 2 / 3).

### Known issues at 0.9.2 (logged in 2026-10-29 code review)
- Fresh installs seed sample progress and stats.
- UI displays an invented 70% passing threshold for practice and mock results.
- Score summary feedback uses hardcoded strengths and focus text.
- Difficulty selector is offered in the UI but ignored during question selection.
- Domain quizzes lose their domain in saved history, and review reloads the whole domain pool.
- Copy references spaced review without a due-date scheduler.
- Android backup is enabled despite on-device-only privacy policy wording.

## [0.9.1] - 2026-10-24 (commit `1c757b1`)

- Dependency diet and version increment (commit `1c757b1`, `1c757b1d3e10d42f8c17d4a1335ff3f5a9f05579`, dated `2026-10-24`, message "chore: remove Firebase dependencies - Increment version to 0.9.1").
- Removed Firebase, Retrofit, OkHttp, and Moshi so the Play Data safety position ("No data collected / No data shared") is true by construction. Audited PASS `2026-10-24`.

## Earlier 2026-10-24 milestones

### Privacy policy and listing assets - 2026-10-24 (commit `53f09d5`)
- Added app listing assets and privacy policy (commit `53f09d5`, dated `2026-10-24`, message "chore: add app listing assets and privacy policy").
- Privacy policy effective `2026-10-24`, live at `https://crieck2010.github.io/FS-Exam-Prep-Mobile-App/privacy.html` (contact `benchmark.test.prep@gmail.com`).
- Listing assets in repo: `listing-assets/icon-512.png` (512x512) and `listing-assets/feature-graphic-1024x500.png` (1024x500).

### Phase 1 repo setup - 2026-10-24 (commit `12ce9e9`)
- Repository-side release preparation audited PASS `2026-10-24`. Upload keystore created separately by Charlie Rieck via Android Studio (never committed to git).

### Phase 0 cleanup - 2026-10-24 (commit `51c7823`)
- Cleanup pass audited PASS `2026-10-24`.
