# soccer-score

HarmonyOS smart watch demo of a football score app: a league list, then matches, standings and top scorers per league, a news image swiper, and local notifications published with Notification Kit. All data is hard-coded; the "live" goals are simulated with timers. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `NavPathStack`; state mixes V1 decorators with `@ObservedV2`/`@Trace` models |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`) |
| Kits | Notification Kit (`notificationManager`), ArkUI (`ArcList`, `ArcListItem`), Basic Services Kit, `@ohos.multimedia.image` |
| Permissions | None |
| Supported devices | Huawei Watch 5 (README) |
| Tests | `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template case |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Starts a 1 s interval that updates `SecondsService` and publishes a notification every 30 s |
| `entry/src/main/ets/pages/Index.ets` | Entry page: main menu and `PageMap`, the route name to component mapping |
| `entry/src/main/ets/pages/Second.ets` | League list; stores the chosen league in `LeagueService` |
| `entry/src/main/ets/pages/LeagueCategory.ets` | Matches, Standings, Players menu of a league |
| `entry/src/main/ets/pages/Matches.ets`, `Standings.ets`, `Players.ets` | League content; `Players.ets` exports `TopScorers` |
| `entry/src/main/ets/pages/News.ets` | `Swiper` with `LazyForEach` over three images |
| `entry/src/main/ets/model/` | Hard-coded leagues, matches, standings, scorers and assists |
| `entry/src/main/ets/viewmodel/NotificationViewmodel.ets` | `sendNotification()`: basic text notification with id 1 |
| `entry/src/main/ets/viewmodel/Singleton.ets`, `SecondsService.ets` | `LeagueService` (selected league name) and the shared seconds counter |

## How the pages share state

- Pages are `NavDestination` components pushed by name on the `pathStack` provided by `Index`. A new page needs a branch in `PageMap`.
- The selected league travels through `LeagueService.getInstance().name`, not through route parameters. The `switch` statements in `Matches.ets`, `Standings.ets` and `TopScorerViewmodel.ets` match on the exact title from `ListModel.ets`.
- A league needs entries in all of those switches. `Eredivisie` is listed but has no data, so its lists are empty.
- `Matches` changes goals of the first four matches every 10 s and indexes `matchList[0]` to `matchList[3]` directly.
- The app never asks for notification permission (`openNotificationPermission` only reads the state): enable notifications for the app in the watch settings.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync (`ohpm install`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Clear every `setInterval` in `aboutToDisappear` when you touch the timers.
- Page size is the fixed string `466px` (`watchSize`); keep the pages consistent.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
