# Flutter 3.50 / Dart 3.14 Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Effort:** medium

**Goal:** Move the template from Flutter 3.47.0 / Dart 3.13 to Flutter 3.50.0 / Dart 3.14 and apply the flutter.dev migrations that touch this repo.

**Architecture:** Bump the FVM pin and SDK floor, drop the `analyzer` override that 3.50 no longer needs, then move every Material/Cupertino import to the standalone `material_ui` / `cupertino_ui` packages with the official `dart fix` code. No behavior change: `material_ui` 1.x matches the frozen framework code.

**Tech Stack:** FVM, Flutter 3.50.0 (Dart 3.14.0, already installed at `~/fvm/versions/3.50.0`), `material_ui`, `cupertino_ui`.

**Spec:** User request "update flutter to 3.50 and dart 3.14, look to flutter.dev documentation for any migration". Sources:
- https://docs.flutter.dev/release/breaking-changes (section "Released in Flutter 3.50")
- https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui
- https://docs.flutter.dev/release/release-notes/release-notes-3.50.0

## Global Constraints

- Flutter `3.50.0`, Dart `3.14.0`. `pubspec.yaml` environment: `sdk: ^3.14.0`.
- Always run through `fvm` (`fvm flutter`, `fvm dart`).
- Never hand-edit `*.freezed.dart`, `*.g.dart`, `*.mocks.dart`.
- Git is read-only for the executor. The planner commits.
- Report goes to `.handoff/flutter-3-50-upgrade/executor.md`.

## Migration triage (already done by the planner, do not redo)

Planner ran 3.50 against a scratch copy. Findings:

| flutter.dev 3.50 item | Hits this repo? |
| --- | --- |
| Material/Cupertino moved to `material_ui` / `cupertino_ui` | Yes. 35 `deprecated_member_use` infos in 32 files. Task 2. |
| Decoupled localizations (`GlobalMaterialLocalizations.delegates`) | Only a commented block in `lib/app/app.dart:44-50`. Task 2. |
| `DropdownButtonFormField` `enabled` / optional `onChanged` | No usage. |
| `Color.withOpacity` deprecation | No usage. |
| Android release-mode engine flags, stricter entrypoint `Intent` checks | No custom engine flags or entrypoint intents. |
| Soft hyphens, RTL `WidgetSpan`, web `viewport-fit=cover` | No usage. |
| compileSdk default | Still 36 in 3.50 (`FlutterExtension.kt:23`). Keep `compileSdk = 37`. |
| `analyzer: ^14` override | No longer needed. 3.50's `flutter_test` lets `test` 1.32 resolve `analyzer` 14.5; build_runner ran clean without the override. |

## Review Focus

1. `dart fix` leaving a file importing both `material_ui` and `cupertino_ui` with an ambiguous-import error. Expect `fvm flutter analyze` to report `No issues found!`.
2. Generated files (`*.freezed.dart`, `*.mocks.dart`) still importing `package:flutter/material.dart`. Expect codegen to regenerate them, analyze stays clean.
3. `.vscode/settings.json` still pointing at `.fvm/versions/3.47.0`. Expect `3.50.0`.
4. Stale "Dart 3.13" / "3.47" wording left in `AGENTS.md`, `README.md`, `android/app/build.gradle.kts`. Expect none outside `docs/superpowers/plans/` (old plans are history, leave them).
5. Removing the override silently downgrading `analyzer` below 14 and breaking `hive_ce_generator`. Expect `pubspec.lock` to keep `analyzer` 14.x and build_runner to succeed.

---

### Task 1: Toolchain bump

**Files:**
- Modify: `.fvmrc`, `.vscode/settings.json`, `pubspec.yaml:8`, `pubspec.yaml:95-101`, `pubspec.lock`
- Modify: `android/app/build.gradle.kts:9-11` (comment only)
- Modify: `AGENTS.md:15`, `AGENTS.md:19`, `README.md:49`

**Interfaces:**
- Produces: a repo that resolves, generates, and tests on Flutter 3.50.0. Task 2 relies on `fvm dart` being 3.14.

- [ ] **Step 1: Switch the pin**

Run: `fvm use 3.50.0 --force`
Expected: `.fvmrc` reads `"flutter": "3.50.0"`. If `.vscode/settings.json` still says `3.47.0`, change `dart.flutterSdkPath` to `.fvm/versions/3.50.0`.

- [ ] **Step 2: Edit `pubspec.yaml`**

Set `environment.sdk` to `^3.14.0`. Delete the whole comment block above `dependency_overrides:` and the `dependency_overrides:` / `analyzer: ^14.0.0` lines (`pubspec.yaml:95-101`).

- [ ] **Step 3: Resolve and generate**

Run: `fvm flutter pub get && fvm dart run build_runner build`
Expected: `Got dependencies!`; `grep -A3 '^  analyzer:' pubspec.lock` shows a `14.` version; build_runner ends with `Built with build_runner`.

- [ ] **Step 4: Update stale wording**

- `android/app/build.gradle.kts:9`: "Flutter 3.47 still" becomes "Flutter 3.50 still". Keep `compileSdk = 37`.
- `AGENTS.md:15`: `**3.50.0** (Dart 3.14)`.
- `AGENTS.md:19`: delete the sentence about the `analyzer: ^14` override. Keep the Freezed sentence.
- `README.md:49`: `**3.50.0**`.

- [ ] **Step 5: Verify**

Run: `fvm flutter --version && fvm flutter test`
Expected: `Flutter 3.50.0` and `Dart 3.14.0`; `All tests passed!` (316 tests).
Run: `fvm flutter analyze`
Expected: only `deprecated_member_use` infos about `package:flutter/material.dart` / `cupertino.dart`. Anything else is a stop-and-report.

### Task 2: Material/Cupertino package migration

**Files:**
- Modify: `pubspec.yaml`, `pubspec.lock`
- Modify: every `lib/` and `test/` file importing `package:flutter/material.dart` or `package:flutter/cupertino.dart` (32 files; `dart fix` picks them)
- Modify: `lib/app/app.dart:44-50` (commented block)

**Interfaces:**
- Consumes: Task 1's 3.50 toolchain.

- [ ] **Step 1: Add the packages**

Run: `fvm flutter pub add material_ui cupertino_ui`
Expected: `pubspec.yaml` gains `material_ui: ^1.11.0` and `cupertino_ui: ^1.1.6` (or newer caret) under `dependencies`. Keep `cupertino_icons`, it ships the icon font.

- [ ] **Step 2: Rewrite imports**

Run: `fvm dart fix --apply --code=migrate_design_widgets && fvm dart fix --apply`
Expected: first command reports 35 fixes in 32 files; second reports `Nothing to fix!` or only import-ordering fixes.

- [ ] **Step 3: Update the commented localizations block**

In `lib/app/app.dart:44-50`, replace the three `Global*Localizations.delegate` lines with the 3.50 form so the hint is correct when someone uncomments it:

```dart
            // localizationsDelegates: [
            //   AppLocalizations.delegate,
            //   ...GlobalMaterialLocalizations.delegates,
            // ],
            // supportedLocales: AppLocalizations.supportedLocales,
```

- [ ] **Step 4: Regenerate and verify**

Run: `fvm dart run build_runner build && fvm flutter analyze && fvm flutter test`
Expected: `No issues found!`; `All tests passed!`.
Run: `grep -rln "package:flutter/material.dart\|package:flutter/cupertino.dart" lib test`
Expected: no output.
Run: `grep -rn "3\.47\|Dart 3\.13" --exclude-dir={.dart_tool,build,.fvm,.git,docs} -I . | grep -v pubspec.lock`
Expected: no tracked-file hits (untracked `ios/Flutter/Generated.xcconfig` etc. regenerate on next build and may be ignored).

- [ ] **Step 5: Report**

Write `.handoff/flutter-3-50-upgrade/executor.md` with the changed file list and the real output of the Step 4 commands. Planner commits as `build: upgrade to Flutter 3.50 and Dart 3.14`.
