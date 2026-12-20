# How To Build Bluetooth Device Dashboard

HarmonyOS smart watch codelab for classic Bluetooth with Connectivity Kit: one scrolling "Bluetooth Control Center" screen that asks for the Bluetooth permission, turns Bluetooth on, lists paired devices, scans for nearby ones for up to 15 s, lets you select a paired device and connect it with `connection.connectAllowedProfiles`, and shows live A2DP, HFP, HID and PAN connection states in profile cards. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 5.1.0(18), target 6.0.1(21) (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Connectivity Kit (`access`, `connection`, `a2dp`, `hfp`, `hid`, `pan`, `baseProfile`, `constant`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH` (requested at runtime), `ohos.permission.DISCOVER_BLUETOOTH`, `ohos.permission.LOCATION` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Init flow (permission, enable, profiles, paired list, scan), scan buttons, selected device, Connect, paired and discovered lists, four `ProfileCard`s |
| `entry/src/main/ets/managers/BluetoothManager.ets` | Singleton: discovery (`discoveryResult`, falls back to `bluetoothDeviceFind`), pair state, `enableBluetooth`, profile creation and `connectionStateChange` listeners, `connectToDevice`, state text and colors |
| `entry/src/main/ets/components/ProfileCard.ets` | Profile title, icon and state (`@Link state`) |

## How it works

- The UI copies manager fields into `@State` through two callbacks, `onStateChange` and `onDeviceListUpdate`; the manager itself is not observed.
- Profile state events update a card only when `deviceId` equals `selectedDeviceAddress`.
- Only paired devices can be selected or connected; pairing is left to system settings. There is no per-profile connect or disconnect: `connectAllowedProfiles` connects what the peer allows.
- `cleanup()` (on `aboutToDisappear`) stops discovery and removes the profile listeners; keep that pairing when adding listeners.
- `setDiscoverableScanMode()` exists but is not called.

## Before it runs

- Use a real watch with Bluetooth; the emulator has no Bluetooth stack. A paired headset, car kit or HID device is needed to see profile states change.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT", "Harmony OS" or "OpenHarmony" for the product, in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
