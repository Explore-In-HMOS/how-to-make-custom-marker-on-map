# Custom Marker Codelab

HarmonyOS smart watch codelab that places custom image markers on a Map Kit map. A full-screen `MapComponent` opens over Istanbul (41.02, 28.99, zoom 12); once the map fires `mapLoad`, the page adds three markers with `MapComponentController.addMarker`, each using its own image resource (`flower`, `paperplane`, `moon_fill`) as the icon. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.2(14) (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon.MarkerOptions`) |
| Permissions | None declared |
| Dependencies | None (no OHPM packages) |
| Bundle name | `com.hmosdemos.wearable.how_to_make_custom_marker_on_map` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Map options, `markerOptions` array (position + icon), `mapLoad` listener that adds the markers |
| `entry/src/main/resources/base/media/flower.png`, `paperplane.png`, `moon_fill.png` | Marker icons |

## Before it runs

- Map Kit only draws tiles for a signed app that AppGallery Connect knows: create the app in AGC with the bundle name above, enable Map Kit, and register the signing certificate fingerprint.
- `entry/src/main/module.json5` has no `metadata` entry `client_id`; Map Kit expects the AGC client ID there.
- The watch needs network access for map tiles.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a signature whose fingerprint is registered in AGC (automatic signing with your Huawei ID works for debug).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Add markers after `mapLoad` (as now), not directly in `mapCallback`, so the map is ready.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized (this README's title "Custom Marker Codelab" does not follow it yet).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
