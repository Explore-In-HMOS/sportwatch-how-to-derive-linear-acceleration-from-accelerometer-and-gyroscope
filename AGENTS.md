# How to Derive Linear Acceleration from Accelerometer and Gyroscope on SportWatch

SportWatch codelab that estimates gravity from the accelerometer and gyroscope, subtracts it to get linear acceleration, and uses the result as a simple fall detector. One page shows raw acceleration, gyroscope, gravity and linear acceleration; above the threshold it vibrates and shows a "FALL!" alert with an "I'M OK" button. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 4.0.0(10), target and compatible (`build-profile.json5`) |
| System modules | `@system.sensor` (`subscribeAccelerometer`, `subscribeGyroscope` and their unsubscribe calls), `@system.vibrator` |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE`, `ohos.permission.VIBRATE` |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | Sensor subscriptions, gravity estimate, fall check, vibration |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Sensor boxes, Start/Stop button and the alert block |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Styles |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the calculation works

| Step | Function | Notes |
|---|---|---|
| Gyroscope event | `onGyroData` | Calls the filter with the time since the last event and a fixed acceleration of 0, 0, 9.8 |
| Accelerometer event | `onAccelData` | Calls the filter with zero rotation and `dt` 0.02, then computes the result |
| Filter | `applyComplementaryFilter` | `updateGravityWithGyro`, then `updateGravityWithAccel` (turns gravity 10% towards the measured direction) |
| Result | `computeLinearAcceleration` | Raw acceleration minus `gravity` |
| Fall check | `onAccelData` | Magnitude above `FALL_THRESHOLD` (25 m/s²), once until the alert is dismissed |

- `gravity`, `running` and `detected` are module variables, not page data; `startMonitoring` resets them.
- `updateGravityWithAccel` rescales gravity to the length of the raw reading, so changes along the gravity direction are mostly cancelled out.
- `updateGravityWithGyro` computes a rotated vector (`newGravQuat`) but does not use it. `ALPHA` and `gyroDrift` are unused too.
- This is a demo, not a validated fall detector. The threshold is a constant; there is no simulation mode and no history.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Real values and vibration need a physical SportWatch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Imports are `@system.sensor` and `@system.vibrator`.
- Unsubscribe both sensors when monitoring stops and in `onDestroy`; subscriptions keep the sensors running.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
