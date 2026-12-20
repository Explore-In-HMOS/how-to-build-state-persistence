# How To Build State Persistence

HarmonyOS smart watch codelab on ArkUI state management, organized as five lessons reachable from a home list. "Persist state" saves accent color, distance unit and watch face with `PersistenceV2` so they survive an app restart, and resets them with `remove()`. "State basics" shows that only `@State`-dependent UI re-renders. "State / Link / Prop" compares a `@Prop` child (local changes) with a `@Link` child (writes back to the parent). "AppStorage / Environment" edits app-wide units, haptics and daily goal with `@StorageLink` and reads the language through `Environment`. "Watch changes" shows a goal badge driven by `@Watch` and a card driven by `@Monitor` on the persisted accent. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; V1 (`@Component`) and V2 (`@ComponentV2`, `@ObservedV2`, `@Trace`, `@Local`, `@Param`, `@Monitor`) state side by side; `Navigation` with `navDestination` builders |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI (`PersistenceV2`, `Type`, `AppStorage`, `Environment`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Color mode | Forced dark in `EntryAbility` |
| Bundle | `com.hmosdemos.wearable.how_to_build_state_persistence` |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Only entry page: `Navigation` host, seeds `AppStorage` (`units`, `haptics`, `dailyGoal`, `accentColor`) and `Environment.envProp('languageCode')`, pushes `home`; calls `registerPersistErrorLogging()` at module load |
| `entry/src/main/ets/pages/RouteBuilders.ets` | One `NavDestination` builder per route |
| `entry/src/main/ets/pages/Home.ets` | Lesson list |
| `entry/src/main/ets/pages/Display.ets` | PersistenceV2 lesson (`@ComponentV2`, `connectDisplayPrefs`, `resetDisplayPrefs`, saved status from `PersistenceV2.keys()`) |
| `entry/src/main/ets/pages/StateBasics.ets`, `Workout.ets`, `Settings.ets`, `Insights.ets` | The other four lessons |
| `entry/src/main/ets/model/DisplayPrefs.ets` | `@ObservedV2` `DisplayPrefs` with nested `WatchFace` (`@Type`), accent, unit, goal and face presets |
| `entry/src/main/ets/model/persistence.ets` | `connectDisplayPrefs`, `resetDisplayPrefs`, `registerPersistErrorLogging` (`notifyOnError`) |
| `entry/src/main/ets/components/` | `LessonScaffold` (V1) and `LessonScaffoldV2`, `LabCard`, `StatTile` (`@Prop`), `SessionControl` (`@Link`), `MonitorCard` (`@Monitor('prefs.accentIndex')`) |
| `entry/src/main/ets/common/` | `AppKeys`, `PageRoutes`, `LessonStyle` constants; `AppNavigator` (path stack and params kept in `AppStorage`) |

## PersistenceV2 rules in this code

- `PersistenceV2.connect` must run after UI init: call it from a member initializer (`@Local prefs = connectDisplayPrefs()`), never at module top level.
- `remove()` disconnects the handle; reassign the result of `resetDisplayPrefs()` or later changes are not saved.
- Persisted classes need `@ObservedV2` with `@Trace` fields; nested objects need `@Type(...)` to be restored with their class.
- `PersistenceV2.keys()` is not reactive; `Display` bumps a `@Local tick` to recompute the saved status.
- `AppStorage` values are seeded on every launch and are not persisted.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; kill and relaunch the app to check persistence. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- A new lesson needs a route in `PageRoutes`, a builder in `RouteBuilders.ets`, a branch in `Index.pageMap` and an entry in the `Home` list.
- Do not mix V1 and V2 decorators inside one component.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
