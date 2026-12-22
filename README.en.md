# Тривога поруч / Tryvoha Poruch — Wear OS

Emerald Vault, Obsidian Prism and Sapphire Flow watch faces for Wear OS 6, using Watch Face Format 4. **[Українська](README.md)**

## Downloads

- [EmeraldVaultWatchFace-1.3.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/EmeraldVaultWatchFace-1.3.0.apk)
- [ObsidianPrismWatchFace-1.2.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/ObsidianPrismWatchFace-1.2.0.apk)
- [SapphireFlowWatchFace-1.2.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/SapphireFlowWatchFace-1.2.0.apk)
- [WatchFaces-1.3.0-source.zip](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/WatchFaces-1.3.0-source.zip)

[SHA-256](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/SHA256SUMS.txt) · [All releases](https://github.com/Alex-bc21/tryvoha-watchfaces/releases)

Share the [project page](https://github.com/Alex-bc21/tryvoha-watchfaces). [Report an issue](https://github.com/Alex-bc21/tryvoha-watchfaces/issues). Public downloads do not require a GitHub account.

**Wear OS 6 / API 36. Archived prerelease collection. These APKs are for watches, not phones.**

## Watch faces

| Name | Version | Package |
|---|---|---|
| Emerald Vault | 1.3.0 | com.emeraldvault.watchface |
| Obsidian Prism | 1.2.0 | com.obsidianprism.watchface |
| Sapphire Flow | 1.2.0 | com.sapphireflow.watchface |

Recovered September 2026 versions. The later prepared Play build 1.4.0 is not included. All three faces can be installed independently.

The alert indicator requires a separate provider, `com.sasha.tryvohaporuch/.complication.AlarmComplicationService`. **Its APK is not included in this release**. The `wear` source module is in the [widget project](https://github.com/Alex-bc21/tryvoha-poruch-android). Installing a face alone does not create an alert-status service. The indicator does not replace official alerts.

## Install and build

On a connected watch run `adb install -r EmeraldVaultWatchFace-1.3.0.apk`, then select the face in watch settings. Use the corresponding APK for the other variants. In-place updates require the same package and signature.

`WatchFaces-1.3.0-source.zip` contains three projects, graphics and font licenses. You need Android SDK Platform 36, Build Tools 36.0.0, a JDK and Bash. Set ANDROID_SDK_ROOT and run `bash build-all-apks.sh`. The script creates a local key; the original key is excluded. A different signature cannot update an original installation in place.

## Verification and limitations

Original APK signatures, versions, ZIP integrity and resource compilation were checked for each project. Animations, AOD and alert status were not tested on physical watches in this publication run.

[User guide](USER-GUIDE.en.md) · [Permissions and data](PRIVACY.en.md) · [Verification report](VERIFICATION.en.md)

Font licenses are in the `docs` directory of the source archive. No separate license has been selected for the author’s code.
