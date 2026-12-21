# Module 1 — First Android App

A college Android project built with **Kotlin** and **Android Studio**. This is my first Android app — a clean starting point that sets up a single-activity app with an edge-to-edge layout and displays a “Hello World!” screen.

## What this project shows

- A single `MainActivity` written in Kotlin
- Edge-to-edge display with proper system-bar inset handling
- A `ConstraintLayout` screen with a centered `TextView`
- Android resources for layouts, themes, colors, strings and launcher icons
- Gradle version catalog for managing dependencies
- Unit test and instrumented test setup

## Tech stack

| Area | Details |
| --- | --- |
| Language | Kotlin |
| UI | XML layouts, ConstraintLayout, Material Components |
| AndroidX | AppCompat, Activity KTX, Core KTX |
| Build | Gradle Kotlin DSL, Android Gradle Plugin 9.5.3 |
| Minimum SDK | API 24 |
| Target / Compile SDK | API 37 |
| Package | `saimodule.first` |

## Project structure

```text
module-1-android-app/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/saimodule/first/MainActivity.kt
│       │   └── res/
│       │       ├── layout/activity_main.xml
│       │       ├── values/
│       │       └── mipmap-*/        # launcher icons
│       ├── test/                    # unit tests
│       └── androidTest/             # instrumented tests
├── gradle/
│   ├── libs.versions.toml           # dependency versions
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
└── gradlew.bat
```

## How to run

1. Clone this repository:
   ```bash
   git clone https://github.com/SaiScripts001/module-1-android-app.git
   ```
2. Open the project folder in **Android Studio**.
3. Let Gradle sync finish.
4. Run the `app` configuration on an emulator or a physical device running **Android API 24 or above**.

## What I learned

- How an Android project is structured in Android Studio
- How `MainActivity` connects Kotlin code to an XML layout
- How resources such as strings, themes and launcher icons are organized
- How Gradle and the version catalog manage app dependencies
- How edge-to-edge layouts handle system-bar insets

---

*College project — Module 1.*
