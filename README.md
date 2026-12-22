# Тривога поруч / Tryvoha Poruch — Wear OS

Emerald Vault, Obsidian Prism and Sapphire Flow watch faces for Wear OS 6, using Watch Face Format 4. **[English](README.en.md)**

## Завантаження

- [EmeraldVaultWatchFace-1.3.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/EmeraldVaultWatchFace-1.3.0.apk)
- [ObsidianPrismWatchFace-1.2.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/ObsidianPrismWatchFace-1.2.0.apk)
- [SapphireFlowWatchFace-1.2.0.apk](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/SapphireFlowWatchFace-1.2.0.apk)
- [WatchFaces-1.3.0-source.zip](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/WatchFaces-1.3.0-source.zip)

[SHA-256](https://github.com/Alex-bc21/tryvoha-watchfaces/releases/download/v1.3.0/SHA256SUMS.txt) · [Усі випуски](https://github.com/Alex-bc21/tryvoha-watchfaces/releases)

Поділитися: [сторінка проєкту](https://github.com/Alex-bc21/tryvoha-watchfaces). [Повідомити про помилку](https://github.com/Alex-bc21/tryvoha-watchfaces/issues). Обліковий запис GitHub для публічних завантажень не потрібний.

**Wear OS 6 / API 36. Архівна попередня добірка. APK призначені для годинника, не телефона.**

## Циферблати

| Назва | Версія | Пакет |
|---|---|---|
| Emerald Vault | 1.3.0 | com.emeraldvault.watchface |
| Obsidian Prism | 1.2.0 | com.obsidianprism.watchface |
| Sapphire Flow | 1.2.0 | com.sapphireflow.watchface |

Відновлені версії вересня 2026 року. Пізніша підготовлена Play-збірка 1.4.0 сюди не входить. Усі три циферблати можна встановити незалежно.

Для індикатора тривоги потрібен окремий постачальник `com.sasha.tryvohaporuch/.complication.AlarmComplicationService`. **Його APK у цьому випуску немає**. Вихідний модуль `wear` є в [проєкті віджета](https://github.com/Alex-bc21/tryvoha-poruch-android). Сам циферблат не створює службу отримання статусу. Індикатор не замінює офіційного оповіщення.

## Встановлення та складання

На підключеному годиннику виконайте `adb install -r EmeraldVaultWatchFace-1.3.0.apk`, потім оберіть циферблат у налаштуваннях. Для інших варіантів використовуйте відповідний APK. Оновлення поверх наявної копії потребує того самого пакета й підпису.

`WatchFaces-1.3.0-source.zip` містить три проєкти, графіку та ліцензії шрифтів. Потрібні Android SDK Platform 36, Build Tools 36.0.0, JDK та Bash. Задайте ANDROID_SDK_ROOT і виконайте `bash build-all-apks.sh`. Скрипт створить локальний ключ, оригінального ключа в архіві немає. Інший підпис не дозволяє оновити оригінальну установку поверх.

## Перевірки та обмеження

Перевірено підписи оригінальних APK, версії, цілісність ZIP і компіляцію ресурсів кожного проєкту. Анімації, AOD та статуси на фізичному годиннику в цьому публікаційному прогоні не перевірялися.

[Посібник користувача](USER-GUIDE.md) · [Дозволи й дані](PRIVACY.md) · [Звіт про перевірку](VERIFICATION.md)

Ліцензії шрифтів збережено в каталозі `docs` архіву вихідного коду. Окремої ліцензії для авторського коду ще не обрано.
