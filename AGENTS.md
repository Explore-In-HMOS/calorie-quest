# CalorieQuest

Smart wearable (HarmonyOS watch) fitness and nutrition tracker with RPG progression: logging a workout (type plus a running timer with a MET-based calorie estimate), a glass of water or a meal (type and 1 to 5 star quality) earns XP in four character stats (Strength, Endurance, Vitality, Focus), which level up and pay out coins. Daily and weekly quests, badges, login and workout streaks, a stats page and a settings page (username, weight, water and step goals, quest difficulty, notifications, haptics) sit on top. Everything is entered by hand and stored locally; no sensor or health data is read. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page with `Navigation` and a `navDestination` builder |
| SDK | `compatibleSdkVersion` 5.0.0(12), no `targetSdkVersion` (`build-profile.json5`); `modelVersion` 5.1.0 |
| Kits | ArkData (`preferences`), Notification Kit (`notificationManager.publish`), Ability Kit, ArkUI; Background Tasks Kit is imported but not used |
| Permissions | `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.NOTIFICATION_CONTROLLER` (declared; none is used or requested at runtime by the code) |
| Third-party packages | None |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Initializes `DataService` and `BackgroundTaskService`, loads `pages/Index`, refreshes the day log on foreground |
| `pages/Index.ets` | `Navigation` host; maps route names (`WorkoutPage`, `WaterPage`, `MealPage`, `StatsPage`, `QuestsPage`, `SettingsPage`) to pages |
| `pages/HomePage.ets` | Level, XP, coins, stat bars, quick actions and today's quests |
| `pages/WorkoutPage.ets`, `WaterPage.ets`, `MealPage.ets` | Logging screens that award XP |
| `pages/QuestsPage.ets`, `StatsPage.ets`, `SettingsPage.ets` | Quest list and reward claim, character stats, profile and goals |
| `services/DataService.ets` (+ `DataServiceUtils.ets`) | Singleton over the `CalorieQuestData` preferences store: profile, daily logs (`daily_log_<date>`), quests, badges |
| `services/RPGService.ets` | XP per activity, stat level-ups, coin rewards |
| `services/QuestService.ets` | Generates daily (3) and weekly (2) quests, tracks progress, claims rewards, cleans up old quests |
| `services/BackgroundTaskService.ets` | Hourly `setInterval` for day rollover, streaks, quest generation and local notifications |
| `models/`, `constants/AppConstants.ets` | Profile, daily log, quest and badge types; XP formula, daily caps, MET values, colors |

## How the game rules work

- Tuning lives in `constants/AppConstants.ets`: `MAX_XP_PER_STAT_PER_DAY` 200, streak bonus 2% per day up to 60%, daily caps (5 workouts, 15 water logs, 6 meals), workout duration 5 to 180 minutes with a 10-minute gap.
- Day rollover and quest generation only run from the hourly timer in `BackgroundTaskService`, which lives as long as the app process; there is no real background task or reminder agent.
- `notificationManager.publish` is called without `requestEnableNotification`, so notifications only show if the user has enabled them for the app.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
