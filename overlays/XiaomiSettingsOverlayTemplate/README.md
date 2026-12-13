<!--
     SPDX-FileCopyrightText: Halcyon Project
     SPDX-License-Identifier: Apache-2.0
-->

# XiaomiSettings Overlay Template

A Runtime Resource Overlay (RRO) template for `org.hlcyn.xiaomi.settings` (`XiaomiSettings`). Copy this package into your device tree, rename it for your device, and enable/configure only the features your hardware supports.

---

## Available Features

All feature toggles are defined in [`res/values/config.xml`](res/values/config.xml) and default to `false`.

| Category | Feature | Config Key | Default |
| :--- | :--- | :--- | :--- |
| **Battery** | Charging Limiter | `config_support_charging_limiter` | `false` |
| **Battery** | Per-app Thermal Profiles | `config_support_thermal` | `false` |
| **Battery** | Thermal Profiles QS Tile | `config_support_thermal_tile` | `false` |
| **Display** | High Brightness Mode (HBM) + Auto-HBM | `config_support_hbm` | `false` |
| **Display** | Background `ColorService` (`IDisplayFeature` AIDL) | `config_support_color_service` | `false` |
| **Display** | High Touch Sampling Rate | `config_support_touch_sampling` | `false` |
| **Display** | Ambient Display / Doze Gestures | `config_support_doze` | `false` |
| **Sound** | Clear Speaker | `config_support_clear_speaker` | `false` |
| **Sound** | Mi Sound Enhancer / Dirac | `config_support_dirac` | `false` |
| **Notifications** | Rear RGB LED | `config_support_light` | `false` |
| **System** | Motorized Popup Camera | `config_support_popup_camera` | `false` |

---

## Renaming the Overlay for Your Device

1. **Copy the template into your device tree**

   For example, copy this directory to `rro_overlays/XiaomiSettingsOverlay` (or `overlay/XiaomiSettingsOverlay_<device>`) inside your device repository.

2. **Rename the Soong Blueprint module in [`Android.bp`](Android.bp)**

   Change `name` from `"XiaomiSettingsOverlayTemplate"` to a unique module name for your device (keep `product_specific: true`):

   ```bp
   runtime_resource_overlay {
       name: "XiaomiSettingsOverlay<Device>",
       product_specific: true,
   }
   ```

3. **Rename the overlay package in [`AndroidManifest.xml`](AndroidManifest.xml)**

   Update the `package` attribute to match your device (for example, `org.hlcyn.xiaomi.settings.overlay.<device>`). Keep `android:targetPackage="org.hlcyn.xiaomi.settings"` unchanged so the overlay still targets `XiaomiSettings`:

   ```xml
   <manifest xmlns:android="http://schemas.android.com/apk/res/android"
       package="org.hlcyn.xiaomi.settings.overlay.<device>">

       <overlay
           android:isStatic="true"
           android:priority="1"
           android:targetPackage="org.hlcyn.xiaomi.settings" />
   </manifest>
   ```

4. **Add the module to your device makefile**

   Include your new `Android.bp` module name in `PRODUCT_PACKAGES` (e.g., in `device.mk`):

   ```makefile
   PRODUCT_PACKAGES += \
       XiaomiSettingsOverlay<Device>
   ```
---

## Adjusting `res/values/config.xml` for Your Device

### 1. Enable Supported Features

In [`res/values/config.xml`](res/values/config.xml), set the `<bool>` toggles for the features your device supports to `true`, and leave unsupported features as `false`.

### 2. Configure Device-Specific Paths, Backends, and Sensors

Update the corresponding parameters for each feature you enabled:

#### Charging Limiter (`config_support_charging_limiter`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_charging_limit_node` | `string` | `/sys/class/power_supply/battery/input_suspend` | Sysfs node that controls charging suspension. |
| `config_charging_limit_suspend_value` | `string` | `1` | Value written to suspend charging. |
| `config_charging_limit_resume_value` | `string` | `0` | Value written to resume charging. |

#### High Brightness Mode (`config_support_hbm`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_hbm_node` | `string` | `/sys/devices/virtual/mi_display/disp_feature/disp-DSI-0/disp_param` | Sysfs node for display HBM control. |
| `config_hbm_enable_value` | `string` | `0x10000` | Value written to enable HBM. |
| `config_hbm_disable_value` | `string` | `0xF0000` | Value written to disable HBM. |
| `config_hbm_auto_lux_threshold` | `integer` | `20000` | Ambient light (lux) threshold for Auto-HBM. |

#### High Touch Sampling Rate (`config_support_touch_sampling`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_touch_sampling_backend` | `string` | `hal` | Backend mode: `"hal"` for `ITouchFeature` AIDL, or `"sysfs"` for direct node writes. |
| `config_touch_sampling_node` | `string` | `/sys/devices/platform/goodix_ts.0/switch_report_rate` | Sysfs node used when `config_touch_sampling_backend` is `"sysfs"`. |

#### Thermal Profiles (`config_support_thermal` / `config_support_thermal_tile`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_thermal_sconfig_node` | `string` | `/sys/class/thermal/thermal_message/sconfig` | Sysfs node for switching thermal profiles. |

#### Ambient Display / Doze Sensors (`config_support_doze`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_doze_has_aod_sensor` | `bool` | `false` | Set to `true` if the device has an AOD sensor. |
| `config_doze_has_pickup_sensor` | `bool` | `false` | Set to `true` if the device has a pickup sensor. |
| `config_doze_has_tilt_sensor` | `bool` | `false` | Set to `true` if the device has a tilt sensor. |
| `config_doze_has_proximity_sensor` | `bool` | `false` | Set to `true` if the device uses a proximity sensor for doze gestures. |
| `config_doze_aod_sensor_type` | `string` | `xiaomi.sensor.aod` | Sensor type string for the AOD sensor. |
| `config_doze_pickup_sensor_type` | `string` | `xiaomi.sensor.pickup` | Sensor type string for the pickup sensor. |
| `config_doze_mode_node` | `string` | `""` (empty) | Optional sysfs node for doze mode (e.g., `/sys/devices/platform/soc/soc:qcom,dsi-display-primary/doze_mode`). |

#### Rear RGB LED (`config_support_light`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config_led_base_path` | `string` | `/sys/class/leds/aw21024_led` | Base sysfs path for the RGB LED controller. |

---

## License

Licensed under the **Apache License 2.0** (`SPDX-License-Identifier: Apache-2.0`), Halcyon Project.
