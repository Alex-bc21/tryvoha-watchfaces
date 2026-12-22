# Watch face guide · Wear OS 6

[Українська](USER-GUIDE.md) · [Downloads](README.en.md) · [Permissions and data](PRIVACY.en.md)

This archived prerelease uses Watch Face Format 4 and requires a watch running Wear OS 6 (API 36). Each face installs independently. The collection excludes Play build 1.4.0.

| Watch face | Module | Version | Package |
|---|---|---|---|
| Emerald Vault | `watchface` | 1.3.0 | `com.emeraldvault.watchface` |
| Obsidian Prism | `obsidian` | 1.2.0 | `com.obsidianprism.watchface` |
| Sapphire Flow | `sapphire` | 1.2.0 | `com.sapphireflow.watchface` |

## Install a face

Download the APK you want and check its [SHA-256](VERIFICATION.en.md). On your computer, open the download directory. Run `adb devices` and use the commands below only when the watch is the sole connected ADB device. Run just the line for your chosen face.

```bash
adb install -r EmeraldVaultWatchFace-1.3.0.apk
adb install -r ObsidianPrismWatchFace-1.2.0.apk
adb install -r SapphireFlowWatchFace-1.2.0.apk
```

Select the face in watch settings. In-place updates require the same package and signing certificate. If the signatures differ, check the origin of both builds before proceeding.

## Alert indicator

**The provider APK is not included.** The watch needs the separate Wear OS service `com.sasha.tryvohaporuch/.complication.AlarmComplicationService`. The [widget project](https://github.com/Alex-bc21/tryvoha-poruch-android) includes the `wear` source module. The phone APK alone cannot supply the watch complication.

| Provider value | Display | Meaning |
|---|---|---|
| `0.0` | Green | The provider reports no active alert |
| `0.5` | Amber | Status unknown or data out of date |
| `1.0` | Red with a pulsing halo in active mode | The provider reports an active alert |

**A blank indicator does not mean the alert has ended.** The slot can be empty if the service is unavailable. The face cannot independently verify freshness. Follow official alerts. Tap the dot for details if the provider supports that action. Its touch area is 56 × 56 on the design canvas.

## Display and motion

Emerald Vault and Obsidian Prism show steps and battery level in matching 150 × 88 ovals. The upper circle displays the selected source icon. Sapphire Flow uses large digital numerals with an animated separator. The designs include Manrope Light and SemiBold, a 27-frame WebP shimmer and a background that responds to tilt. The 466 × 466 background extends beyond the 450 × 450 canvas. Always-on display disables animations and some decorative layers. The layouts omit heart rate, calories, sunrise and sunset.

## Build from source

Extract `WatchFaces-1.3.0-source.zip`. Install a JDK, Bash, Android SDK Platform 36 and Build Tools 36.0.0. Set `ANDROID_SDK_ROOT` to the SDK directory. From the extracted project root, run

```bash
bash build-all-apks.sh
```

The script writes signed APKs to `release/` and generates a local test key in `signing/` if needed. The original key is excluded. APKs signed with the generated key cannot update the published APKs in place. See the [verification report](VERIFICATION.en.md) for the limits of the device checks.
