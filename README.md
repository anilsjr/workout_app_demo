# FitLynx

**Gym & Fitness App** — personalized workout programs built from 1,500+ exercises, tailored to your body, goals, and schedule.

Flutter · Android · iOS

---

## About

FitLynx is a mobile fitness app that guides users through a short onboarding flow, then delivers curated training programs with guided workout sessions, progress tracking, and a clean dark/light UI.

---

## Features

- **Personalized onboarding** — 8-step profile setup (gender, focus areas, physical stats, activity level, goals, weekly plan)
- **Body heatmap selection** — tap muscle groups on an interactive front/back body chart
- **Curated programs** — beginner to advanced plans (e.g. Height Increase, Stamina Builder) with difficulty and duration tags
- **Guided workouts** — exercise illustrations, rest timers, skip/+20s controls, and session progress
- **Workout summary** — calories, time, exercises completed, and confetti celebration on finish
- **Progress dashboard** — lifetime stats, weekly charts, and weight tracking over time
- **Settings hub** — workout preferences, appearance, billing, privacy, and support
- **Dark & light themes** — system-aware theme switching

---

## Screenshots

### Welcome & onboarding

| Welcome | Gender | Focus areas |
|:---:|:---:|:---:|
| ![Welcome screen](app-screenshots/1000123445.png) | ![Select gender](app-screenshots/1000123446.png) | ![Focus areas](app-screenshots/1000123447.png) |

| Physical info | Activity level | Workout goals |
|:---:|:---:|:---:|
| ![Physical info](app-screenshots/1000123448.png) | ![Activity level](app-screenshots/1000123449.png) | ![Workout goals](app-screenshots/1000123450.png) |

| Plan generation |
|:---:|
| ![Creating personalized plan](app-screenshots/1000123451.png) |

### Training & progress

| Your programs | Workout session | Workout complete |
|:---:|:---:|:---:|
| ![Your programs](app-screenshots/1000123441.png) | ![Workout session](app-screenshots/1000123453.png) | ![Congratulations](app-screenshots/1000123454.png) |

| Report | Settings |
|:---:|:---:|
| ![Report dashboard](app-screenshots/1000123442.png) | ![Settings](app-screenshots/1000123443.png) |

---

## Tech stack

| Layer | Tools |
|---|---|
| Framework | [Flutter](https://flutter.dev) · Dart 3.10+ |
| State management | [Riverpod](https://riverpod.dev) |
| Routing | [go_router](https://pub.dev/packages/go_router) |
| Local storage | Hive · SharedPreferences · flutter_secure_storage |
| Networking | Dio |
| UI & media | Google Fonts · Lottie · bodychart_heatmap · cached_network_image |
| Audio & feedback | just_audio · flutter_tts · vibration · confetti |

---

## Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.10 or later)
- Xcode (iOS) or Android Studio / SDK (Android)
- A `.env` file in the project root (included in app assets)

### Run locally

```bash
# Clone the repo
git clone <your-repo-url>
cd workoutapp2-main

# Install dependencies
flutter pub get

# Generate Riverpod / Freezed code (if needed)
dart run build_runner build --delete-conflicting-outputs

# Run on a connected device or emulator
flutter run
```

### Build

```bash
# Android APK
flutter build apk --release

# iOS (requires macOS + Xcode)
flutter build ios --release
```

---

## Project structure

```
lib/
├── core/           # Router, theme, services, network, storage
├── features/
│   ├── splash/
│   ├── onboarding/ # Multi-step profile setup
│   ├── home/       # Program list & detail
│   ├── workout/    # Session flow & completion
│   ├── main/       # Bottom navigation shell
│   └── settings/
└── main.dart
assets/
├── workout_data/   # Exercise & program JSON (Men / Women)
├── exercises/
├── images/
└── sounds/
```

---

## License

This project is for demonstration purposes. All rights reserved unless otherwise specified.
