# Звіт про перевірку · 24 листопада 2026 року

[English](VERIFICATION.en.md) · [Завантаження](README.md)

[Попередній випуск v1.3.0](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/tag/v1.3.0) містить початкові APK, відновлені разом із відповідними проєктами. З публічного ZIP вилучено ключі підпису та кеші складання. Перевірено підписи APK, назви пакетів, версії й цілісність ZIP. Ресурси кожного проєкту окремо скомпільовано за допомогою Android SDK 36.1. У випуску збережено початкові APK.

Під час публікації не проводили повторної перевірки за схемою WFF та не перевіряли анімації, постійно ввімкнений екран і актуальні статуси тривоги на фізичному годиннику. Файл `VALIDATION.md` в архіві, якщо він є, стосується вересня 2026 року. Окремого APK постачальника даних про тривогу в цьому випуску немає.

Звірте кожен завантажений файл із [SHA256SUMS.txt](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/SHA256SUMS.txt). Значення `apk_sha256` нижче ідентифікують файли APK. Відбиток сертифіката ідентифікує підписувача.

```json
{
  "emerald": {
    "compilation": "PASS",
    "signature": "Signer #1 certificate DN: CN=Emerald Vault, O=Local Build, C=UA\nSigner #1 certificate SHA-256 digest: 437d2f740fa07f9a93b9fe284a6dd8e31c4aecaa548c66164fdd547db591a7d9\nSigner #1 certificate SHA-1 digest: aad634285d9fb0e9cb406b71ca75a3c5882d3440\nSigner #1 certificate MD5 digest: 0e239223848b186a9254f64988ce7fb7\n",
    "metadata": [
      "package: name='com.emeraldvault.watchface' versionCode='4' versionName='1.3.0' platformBuildVersionName='16' platformBuildVersionCode='36' compileSdkVersion='36' compileSdkVersionCodename='16'",
      "sdkVersion:'36'",
      "targetSdkVersion:'36'"
    ],
    "apk_sha256": "e88fa42037611149cf2232fe29bc1c6c5b5d41c4337e8caa3a4295fa281be439"
  },
  "obsidian": {
    "compilation": "PASS",
    "signature": "Signer #1 certificate DN: CN=Emerald Vault, O=Local Build, C=UA\nSigner #1 certificate SHA-256 digest: 437d2f740fa07f9a93b9fe284a6dd8e31c4aecaa548c66164fdd547db591a7d9\nSigner #1 certificate SHA-1 digest: aad634285d9fb0e9cb406b71ca75a3c5882d3440\nSigner #1 certificate MD5 digest: 0e239223848b186a9254f64988ce7fb7\n",
    "metadata": [
      "package: name='com.obsidianprism.watchface' versionCode='3' versionName='1.2.0' platformBuildVersionName='16' platformBuildVersionCode='36' compileSdkVersion='36' compileSdkVersionCodename='16'",
      "sdkVersion:'36'",
      "targetSdkVersion:'36'"
    ],
    "apk_sha256": "9353338ac31f0fd674737b86904684760376f0cd5edaf48812230f2240eb6312"
  },
  "sapphire": {
    "compilation": "PASS",
    "signature": "Signer #1 certificate DN: CN=Emerald Vault, O=Local Build, C=UA\nSigner #1 certificate SHA-256 digest: 437d2f740fa07f9a93b9fe284a6dd8e31c4aecaa548c66164fdd547db591a7d9\nSigner #1 certificate SHA-1 digest: aad634285d9fb0e9cb406b71ca75a3c5882d3440\nSigner #1 certificate MD5 digest: 0e239223848b186a9254f64988ce7fb7\n",
    "metadata": [
      "package: name='com.sapphireflow.watchface' versionCode='3' versionName='1.2.0' platformBuildVersionName='16' platformBuildVersionCode='36' compileSdkVersion='36' compileSdkVersionCodename='16'",
      "sdkVersion:'36'",
      "targetSdkVersion:'36'"
    ],
    "apk_sha256": "b94d4f003d13ded2706acf21c248eaf6f076827f29108cee4af67d61de56cff4"
  }
}
```
