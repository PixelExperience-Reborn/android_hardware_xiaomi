# PixelExperience-Reborn — Xiaomi hardware

Xiaomi-specific pieces of PixelExperience-Reborn Android 17 for mondrian
that are not device trees.

| Directory | What | Used by |
|---|---|---|
| `telephony/` | `xiaomi-telephony-stub`: `android.telephony.TelephonyBaseUtilsStub`, the HyperOS framework class the stock Xiaomi IMS and telephony apps call (`isMiuiRom()`), as in LineageOS `hardware/xiaomi` | `device/xiaomi/sm8450-common` (boot classpath) |

The repository has no `soong_namespace`: a library on the boot classpath
must be in the root Soong namespace (see `telephony/Android.bp`).
