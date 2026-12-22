# TakeAttendanceApp

Smart watch attendance demo. The main page lists attendance records in an `ArcList` (one hard-coded past day and "Today"); tapping a record opens a detail page that reads the current location with Location Kit, computes the Haversine distance to a fixed company coordinate and accepts a check-in or check-out only within 100 m. A first record after 08:00 is marked late, and each accepted touch vibrates the watch. Records live only in memory. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a singleton `NavPathStack` (`NavigationService`) |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Location Kit (`geoLocationManager`), Sensor Service Kit (`vibrator`), ArkUI (`ArcList`, `PromptAction`), Ability Kit (`abilityAccessCtrl`) |
| Permissions | `ohos.permission.APPROXIMATELY_LOCATION`, `LOCATION`, `LOCATION_IN_BACKGROUND`, `KEEP_BACKGROUND_RUNNING`, `VIBRATE` (`module.json5`). The code uses only the two location permissions and `VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | `Navigation` host; routes `Detail` to `AttendanceDetailPage` |
| entry/src/main/ets/pages/AttendanceMainPage.ets | Record list, runtime permission request on appear |
| entry/src/main/ets/pages/AttendanceDetailPage.ets | Location check, `companyLocation`, `maxDistance`, touch handling, vibration |
| entry/src/main/ets/models/AttendanceRecord.ets | Record model: first/last entry times, status `waiting`/`pending`/`approved`/`late`, 08:00 rule |
| entry/src/main/ets/services/LocationService.ets | Single fix with timeout, continuous updates, Haversine `distanceMeters` |
| entry/src/main/ets/components/AttendanceCard.ets | List card for one record |
| entry/src/main/ets/utils/ | `GlobalContext`, `PermissionUtils` (unused), `PromptUtils` |
| entry/src/main/resources/base/profile/route_map.json | Leftover router map; not referenced from `module.json5` |

## Before it runs

- `companyLocation` in `AttendanceDetailPage.ets` is an example coordinate (Ankara). Set it to the real site, and adjust `maxDistance` (meters).
- Location services must be on and the location permissions granted; indoors, Wi-Fi improves the fix.

## Gotchas

- The detail page gets its record as a JSON string through the `Navigation` param and parses it with `JSON.parse`, which drops the `AttendanceRecord` prototype. Rebuild an `AttendanceRecord` instance before calling its methods.
- `currentTime` is set once in `aboutToAppear`; `timerId` is never started, so the clock does not tick.

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
