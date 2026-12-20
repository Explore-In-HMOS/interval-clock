# Interval Clock

Interval timer for the smart wearable (HarmonyOS watch), aimed at sports and outdoor users. The dashboard starts favorite or recent routines; a timer runs warm-up, alternating fast and slow phases for a number of rounds, and cool-down, with haptic cues and optional keep-screen-on. Users create, edit, favorite and delete presets, review session history and simple insights (streaks, completion), and change settings. An interrupted session can be recovered on the next launch. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page with `Navigation` and a `navDestination` builder |
| SDK | Compatible 5.0.2(14), no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Sensor Service Kit (`vibrator`), ArkUI (`window.setWindowKeepScreenOn`), Ability Kit, Core File Kit (backup extension only) |
| Permissions | `ohos.permission.VIBRATE` |
| Storage | `PersistentStorage` / `AppStorage` string keys holding versioned JSON envelopes |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Dashboard and `Navigation` host; routes by name to the page builders |
| `entry/src/main/ets/pages/Timer/Timer.ets` | Running session: phases, rounds, keep-awake, pushes the summary |
| `entry/src/main/ets/pages/Presets/`, `History/`, `Insights/`, `Settings/`, `SessionSummary/` | Other `NavDestination` pages |
| `entry/src/main/ets/common/routing/AppRoutes.ets` | Route names and typed route params |
| `entry/src/main/ets/common/models/` | `AppSettings` (defaults), `IntervalPreset`, session plan/result models |
| `entry/src/main/ets/common/constants/TimerConstants.ets` | Countdown, delays and phase gradients |
| `entry/src/main/ets/data/repositories/` | Settings, presets, session history and active-session recovery persistence |
| `entry/src/main/ets/viewmodel/TimerService.ets` | Timer logic |
| `entry/src/main/ets/viewmodel/HapticCoachService.ets` | Vibration patterns by intensity |
| `entry/src/main/ets/viewmodel/HistoryInsightsService.ets` | Streaks and adherence from history |
| `entry/src/main/ets/viewmodel/DailyReminderService.ets` | Formats the reminder time; no system reminder is scheduled |

## Data model

- Each repository owns one storage key (for example `intervalClock.settings.v1`) with a `{ version, ... }` envelope and normalizes values on load (minimum durations and repetitions). Bump the schema version and keep the normalize path when changing a model.
- The daily reminder is only stored; `DailyReminderService` returns `scheduled-fallback` and does not use a reminder API.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later (README: 5.1.0.842); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator (vibration only on a real watch). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Release keep-screen-on when a session ends or the timer page leaves.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
