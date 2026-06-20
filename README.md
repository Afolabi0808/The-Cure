# The Cure — Flutter Starter

This starter turns the default Flutter counter app into a real daily manifestation and wellness companion.

## What is included

- Original logo and app icon assets
- Onboarding with medical safety disclaimer
- Daily dashboard and Cure Score
- Daily affirmations and healing rituals
- Mood, energy, sleep, stress, symptom, gratitude, and manifestation check-ins
- Intention/manifestation goals with daily streaks
- 7-day trend chart using Flutter CustomPainter
- Local persistence using shared_preferences
- Daily reminder notifications using flutter_local_notifications
- Data export to clipboard for backup or doctor preparation
- Safety screen and reset option

## Install into your existing Flutter project

Copy these files/folders into your Flutter project root:

```text
pubspec.yaml
lib/main.dart
assets/brand/the_cure_logo.png
assets/brand/the_cure_icon.png
android/app/src/main/AndroidManifest.xml
android/app/src/main/res/values/keep.xml
```

Then run:

```bash
flutter clean
flutter pub get
dart run flutter_launcher_icons
flutter run
```

## Android notification Gradle setup

If your project fails to build after adding notifications, update `android/app/build.gradle.kts` or `android/app/build.gradle`.

### Kotlin DSL: android/app/build.gradle.kts

Inside `android { ... }`:

```kotlin
compileSdk = 36

defaultConfig {
    minSdk = 24
    multiDexEnabled = true
}

compileOptions {
    isCoreLibraryDesugaringEnabled = true
    sourceCompatibility = JavaVersion.VERSION_17
    targetCompatibility = JavaVersion.VERSION_17
}
```

Inside `dependencies { ... }`:

```kotlin
coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
```

### Groovy: android/app/build.gradle

Inside `android { ... }`:

```groovy
compileSdk 36

defaultConfig {
    minSdk 24
    multiDexEnabled true
}

compileOptions {
    coreLibraryDesugaringEnabled true
    sourceCompatibility JavaVersion.VERSION_17
    targetCompatibility JavaVersion.VERSION_17
}
```

Inside `dependencies { ... }`:

```groovy
coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.1.4'
```

## Safety language

Keep the disclaimer in onboarding, settings, and export:

> The Cure helps you organize your wellness, mindset, habits, and health reflections. It does not diagnose, treat, cure, prescribe, or replace medical professionals. For urgent or serious health concerns, contact a qualified healthcare provider.

