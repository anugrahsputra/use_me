# Android Gradle / AGP / Kotlin Bump Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Effort:** medium

**Goal:** Move the Android build from Gradle 9.1.0 / AGP 9.0.1 / KGP 2.3.20 to Gradle 9.5.0 / AGP 9.3.3 / KGP 2.4.21, the newest Gradle/AGP pair in Flutter 3.50's compatibility table.

**Architecture:** Three version strings in two files. All three current values sit below Flutter 3.50's hard-error floor (Gradle 9.3.1, AGP 9.1.1, KGP 2.4.10, from `flutter_tools/gradle/src/main/kotlin/DependencyVersionChecker.kt`). Flutter 3.50's table (`flutter_tools/lib/src/android/gradle_utils.dart:822-833`) stops at AGP 9.3 + Gradle 9.5.0. AGP 9.4 needs Gradle 9.6.0, which is past Flutter 3.50's known Gradle maximum, so it is out.

**Tech Stack:** Gradle wrapper, Android Gradle Plugin, Kotlin Gradle Plugin, Flutter 3.50.0 via FVM.

**Spec:** User request "update gradle and agp version". User first picked Gradle 9.5.0 + AGP 9.4.1, then switched to AGP 9.3.3 after the build showed AGP 9.4.1 needs Gradle 9.6.0. User also asked to bump Kotlin to 2.4.21 in the same change.

## Global Constraints

- Gradle `9.5.0`, AGP `9.3.3`, Kotlin Android plugin `2.4.21`. Exact values, no newer.
- Keep `android.newDsl=false` and `android.builtInKotlin=false` in `android/gradle.properties`. Flutter's template sets them.
- Always run through `fvm`.
- Git is read-only for the executor. The planner commits.
- Report goes to `.handoff/android-gradle-agp-bump/executor.md`.

## Review Focus

- A latte debug APK must build without Flutter printing a Gradle, AGP or KGP version warning or error.
- `compileSdk = 37` in `android/app/build.gradle.kts` must keep building. AGP 9.0.1 needed `android.suppressUnsupportedCompileSdk=37`; AGP 9.3.3 may not.

---

### Task 1: Bump versions and verify the Android build

**Files:**
- Modify: `android/gradle/wrapper/gradle-wrapper.properties` (`distributionUrl`)
- Modify: `android/settings.gradle.kts` (plugins block)
- Maybe modify: `android/gradle.properties` (the `suppressUnsupportedCompileSdk` line and its comment)

- [ ] **Step 1: Set the versions**

`distributionUrl=https\://services.gradle.org/distributions/gradle-9.5.0-all.zip`
`id("com.android.application") version "9.3.3" apply false`
`id("org.jetbrains.kotlin.android") version "2.4.21" apply false`

- [ ] **Step 2: Build**

Run: `fvm flutter build apk --debug --flavor latte -t lib/main_latte.dart --dart-define-from-file=.env.latte.json`
Expected: `✓ Built build/app/outputs/flutter-apk/app-latte-debug.apk`, and no line in the output mentioning a Gradle, Android Gradle Plugin or Kotlin version warning. If `.env.latte.json` is missing, use `.env.latte.json.example` via `--dart-define-from-file=.env.latte.json.example` and say so in the report. Do not create `.env.latte.json`.

- [ ] **Step 3: Try dropping the compileSdk suppression**

Remove `android.suppressUnsupportedCompileSdk=37` and the comment line above it from `android/gradle.properties`, then rerun Step 2.
- Builds clean with no compileSdk warning: keep it removed.
- Warns or fails about compileSdk 37: restore both lines exactly, but change the comment's `AGP 9.0.1` to `AGP 9.3.3`.

- [ ] **Step 4: Workspace checks**

Run: `fvm flutter analyze` → `No issues found!`
Run: `fvm flutter test` → all pass.

- [ ] **Step 5: Report**

Write `.handoff/android-gradle-agp-bump/executor.md` with the changed file list, the Step 3 outcome, and the tail of each command's real output.
