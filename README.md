# igxtulGram (iGX)

[![igxtulGram CI](https://github.com/igxtull/igxtulgram/actions/workflows/build.yml/badge.svg)](https://github.com/igxtull/igxtulgram/actions/workflows/build.yml)
![Java 8](https://shields.io)
![Android minSdk 21](https://shields.io)
![Zero Dependencies](https://shields.io)

[English](#english) | [Русский](#русский)

---

## English

**igxtulGram (iGX)** is a lightweight, zero-dependency customization engine and Android UI layer built for Telegram for Android client forks (v1.0.0).

> **Note:** This repository provides the **core customization engine**, Android integration layer, programmatic settings screen, and theme presets. To build a complete client APK, integrate these modules into a Telegram Android source tree following `docs/INTEGRATION.md`, or check out the ready-to-build client fork: [igxtull/igxtulgram-exteraless](https://github.com/igxtull/igxtulgram-exteraless).

### ✨ Key Features

- **Theme Presets & JSON Support:** 5 built-in themes (`Midnight`, `AMOLED`, `Nord`, `Paper`, `Neon`) plus custom JSON themes.
- **Non-Destructive Overrides:** Switching presets preserves your manual tweaks — only modified ("dirty") keys are stored on top of the active theme.
- **Granular Color & Layout Controls:** Customize accent, background, incoming/outgoing message bubbles, text, status bar colors, bubble corner radius, font size, and wallpaper dimming.
- **UI & Visual Flags:** Toggle round avatars, timestamps, checkmarks, compact chat lists, gradients, and wallpaper blur.
- **Custom Fonts:** Load custom `.ttf` fonts directly from `assets` (e.g., `fonts/inter.ttf`).
- **Modular Architecture:** Toggleable customization modules (`Feature`) for high-contrast text, status bar tinting, and gradients.
- **One-Click Backup:** Export and import your entire configuration as a single JSON string.
- **Zero-Dependency Core & Self-Test:** Pure Java 8 core (`core/`) with a built-in JSON parser and a standalone 23-check test suite (`EngineSelfTest`) requiring neither Android nor JUnit.

### 📂 Project Structure

```text
IgxtulGram/
├── core/            # Pure Java 8 logic (zero Android/third-party dependencies)
│   └── src/main/java/com/igxtul/gram/core/
│       ├── Json.java             # Lightweight dependency-free JSON parser/serializer
│       ├── ColorUtil.java        # ARGB manipulation, contrast & dimming utilities
│       ├── ModConfig.java        # Key-value store tracking "dirty" user overrides
│       ├── Theme.java            # Theme model (config + metadata)
│       ├── ThemeResolver.java    # Merges base theme with user overrides
│       ├── PresetManager.java    # Built-in and custom JSON presets
│       ├── ConfigStore.java      # Storage abstraction interface
│       ├── CustomizationTarget   # Contract with Telegram UI components
│       ├── Feature.java          # Modular customization interface
│       ├── CustomizationEngine   # Main facade for the engine
│       └── features/             # 3 built-in feature modules
│   └── src/test/java/.../EngineSelfTest.java
├── android/         # Android implementation layer
│   └── src/main/java/com/igxtul/gram/android/
│       ├── AndroidConfigStore    # SharedPreferences backend
│       ├── AndroidTarget         # Applies styles to Views, bubbles & fonts
│       ├── ModSettingsActivity   # Programmatic settings UI (pure Java, no XML)
│       └── IgxtulGram            # Entry point
├── themes/          # Ready-to-use JSON theme presets
└── docs/            # Integration guide & theme schema
```

### 🌐 Ecosystem & Related Repositories

- **Customization Engine (this repo):** [github.com/igxtull/igxtulgram](https://github.com/igxtull/igxtulgram)
- **Full Mod Client (ExteraGram + AyuGram + igxtulGram):** [github.com/igxtull/igxtulgram-exteraless](https://github.com/igxtull/igxtulgram-exteraless) — built on top of the open-source [exteraless](https://github.com/exteraless/exteraless) fork (Telegram 13.2.2) with the **iGX** button, settings screen, bubble tinting, and 5 presets integrated.
- **Vanilla Integration Sandbox:** [github.com/igxtull/Telegram-igxtulgram](https://github.com/igxtull/Telegram-igxtulgram) — used to test clean upstream Telegram integration.

### 🚀 Quick Start & CI

1. **Run Core Self-Tests (requires JDK 8+):**
   ```bash
   javac -d out $(find core/src/main/java core/src/test/java -name '*.java')
   java -cp out com.igxtul.gram.core.EngineSelfTest
   ```
   Expected output: `igxtulGram core: ALL OK (23 checks)`.

2. **Integrate into a Telegram Fork:** Follow the step-by-step instructions in `docs/INTEGRATION.md`.
3. **CI Artifacts:** GitHub Actions automatically runs the core self-test suite and builds `artifacts/igxtulgram-debug.aar` without needing a local Android SDK (downloadable via `gh run download`). Full APKs are built via the `Build igxtulGram Telegram` workflow in `igxtulgram-exteraless`.

### 📋 Compatibility & Disclaimer

- **Requirements:** Java 8+, Android `minSdk 21`, zero external libraries.
- **Disclaimer:** This project is not affiliated with Telegram. When distributing forks, do not use the official Telegram name or logo and comply with the upstream source license.

---

## Русский

Клиент-мод для Android-версии Telegram, заточенный под кастомизацию.
Название собрано из ника **igxtul** + `gram` (Telegram). Версия 1.0.0.

> Что это: готовый **движок кастомизации** + Android-слой + экран настроек + пресеты.
> Это не готовый APK: чтобы получить рабочий клиент, нужно взять исходник
> Telegram Android и встроить эти исходники по инструкции в `docs/INTEGRATION.md`.
> Сборка форка Telegram — тяжёлая, обычно делается на ПК с Android SDK/NDK.

### Что умеет

- **Темы**: 5 встроенных пресетов (Midnight, AMOLED, Nord, Paper, Neon) и свои темы в JSON.
- **Приоритет правок**: смена темы не стирает ручные настройки — хранится только то, что вы изменили.
- **Цвета**: акцент, фон, входящие/исходящие пузыри, текст, статус-бар.
- **Размеры**: радиус пузырей, размер текста, затемнение обоев.
- **Флаги**: круглые аватары, время, галочки, компактный список, градиент, размытие обоев.
- **Шрифт**: путь к TTF в `assets` (например `fonts/inter.ttf`).
- **Модули**: контрастный текст, цвет статус-бара, градиент — включаются отдельно.
- **Экспорт/импорт** всех настроек одной JSON-строкой.
- **Self-test** ядра без JUnit и без Android.

### Структура

```text
IgxtulGram/
├── core/            чистая Java-логика, не зависит от Android
│   └── src/main/java/com/igxtul/gram/core/
│       ├── Json.java             мини-JSON без зависимостей
│       ├── ColorUtil.java        ARGB, контраст, затемнение
│       ├── ModConfig.java        ключ-значение + "грязные" ключи
│       ├── Theme.java            тема = конфиг + метаданные
│       ├── ThemeResolver.java    тема + правки пользователя
│       ├── PresetManager.java    встроенные и свои темы
│       ├── ConfigStore.java      абстракция хранилища
│       ├── CustomizationTarget   контракт с UI Telegram
│       ├── Feature.java          модули кастомизации
│       ├── CustomizationEngine   фасад мода
│       └── features/             3 готовых модуля
│   └── src/test/java/.../EngineSelfTest.java
├── android/        реализация Android-слоя
│   └── src/main/java/com/igxtul/gram/android/
│       ├── AndroidConfigStore    SharedPreferences
│       ├── AndroidTarget         применение к View, пузырям, шрифту
│       ├── ModSettingsActivity   экран настроек (кодом, без XML)
│       └── IgxtulGram            точка входа
├── themes/          готовые JSON-темы
└── docs/            интеграция и формат тем
```

Репозиторий: https://github.com/igxtull/igxtulgram

Готовый мод-клиент (все фичи ExteraGram + AyuGram + igxtulGram):
https://github.com/igxtull/igxtulgram-exteraless

База — открытый форк [exteraless](https://github.com/exteraless/exteraless)
на той же версии Telegram 13.2.2, с открытыми классами AyuGram. Сверху наложен
наш мод: кнопка **iGX**, экран настроек, тонировка пузырей и 5 пресетов.

Раньше использовался форк https://github.com/igxtull/Telegram-igxtulgram —
на нём проверялась интеграция с чистым Telegram.

GitHub Actions без ПК собирает AAR и гоняет self-test ядра; готовый AAR кладётся
в `artifacts/igxtulgram-debug.aar` (скачивается командой `gh run download`).
Полноценный APK собирается workflow `Build igxtulGram Telegram` в репозитории
`igxtulgram-exteraless`.

### Быстрый старт

1. Проверить ядро (нужен JDK):
   ```bash
   javac -d out \$(find core/src/main/java core/src/test/java -name '*.java')
   java -cp out com.igxtul.gram.core.EngineSelfTest
   ```
   Ожидаемо: `igxtulGram core: ALL OK (23 checks)`.
2. Встроить в форк Telegram: `docs/INTEGRATION.md`.
3. Собрать APK через Gradle/Android Studio в исходнике Telegram.

### Совместимость

- Java 8, Android minSdk 21.
- Без сторонних библиотек: свою JSON-логику можно использовать хоть в чистой Java.
- Не аффилирован с Telegram. При публикации форка не используйте официальное название/логотип и соблюдайте условия лицензии исходников.

Сделано под ник **igxtul**.
