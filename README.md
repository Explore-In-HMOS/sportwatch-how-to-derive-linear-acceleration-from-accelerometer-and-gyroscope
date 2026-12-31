> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/sportwatch-how-to-derive-linear-acceleration-from-accelerometer-and-gyroscope/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to Derive Linear Acceleration from Accelerometer and Gyroscope on SportWatch

**How to Derive Linear Acceleration from Accelerometer and Gyroscope on SportWatch** is a SportWatch application that monitors accelerometer and gyroscope data to detect potential fall events.
It provides real-time sensor monitoring, configurable detection thresholds, a mock simulation mode for testing, and a fall history log.

# Preview
<div>
  <img src="screenshots/1.png" width="24%">
  <img src="screenshots/2.png" width="24%">
  <img src="screenshots/3.png" width="24%">
</div>

# Use Cases
- Start / Stop Fall Monitoring
- View live sensor values (Accelerometer / Gyroscope)
- Detect falls and show an alert screen

# Technology
## Stack
**Languages**: JS

**Frameworks**: HarmonyOS SDK 4.0.0(10)

**Tools**: DevEco Studio 6.1.1

**Libraries/Kits**: 
  - @system.vibrator 
  - @system.sensor

# Directory Structure
```
entry\src\main\js
└───MainAbility
    │   app.js
    └───pages
        ├───index
        │      index.css
        │      index.hml
        └──────index.js
```

# Constraints and Restrictions
## Supported Device
- Huawei Sport (Lite) Watch GT 4/5/6
- Huawei Sport (Lite) GT4/5 Pro
- Huawei Sport (Lite) Fit 3/4
- Huawei Sport (Lite) D2
- Huawei Sport (Lite) Ultimate
# License
**How to Derive Linear Acceleration from Accelerometer and Gyroscope on SportWatch** is distributed under the terms of the MIT License
See the [LICENSE](./LICENSE) for more information.
