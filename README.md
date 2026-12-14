<div align="center">

# 🌱 GroveQuest — Gamified To-Do & Focus Companion

**A nature-themed Flutter productivity app built as a college mobile application project.**

[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-%5E3.13.4-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Material 3](https://img.shields.io/badge/UI-Material%203-588157?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![College Project](https://img.shields.io/badge/🎓%20Project-College%20Mobile%20App-D97706?style=for-the-badge)](#about-this-college-project)

</div>

---

## 🎓 About This College Project

> **Note:** **GroveQuest** is a **university/college project** I built during my time in college to explore mobile application development with **Flutter** and **Dart**.  
> The goal was to turn everyday study tasks and Pomodoro focus sessions into an engaging, gamified experience—complete with local data persistence, custom theme extensions, and an animated evolving Spirit Tree companion.

---

## ✨ Key Features

- 🌳 **Evolving Spirit Tree Companion** — Watch your animated companion grow across three visual stages (**Moss Sprout**, **Forest Bonsai**, and **Sacred Elder**) as you earn XP and level up.
- ✅ **Quest Management (To-Do List)** — Create, filter (**All**, **Active**, **Done**), complete, prioritize (**Important** ⭐), and delete tasks with category and difficulty tags.
- ⏱️ **Study Focus Timer** — Built-in Pomodoro & custom focus timer with presets (**15m Sprint**, **25m Classic**, **45m Deep**, **10s Demo**) plus a **1–60 minute** custom slider that rewards **+30 XP** per completed session.
- 📈 **XP & Leveling System** — Earn XP from quests and focus sessions (`100 XP` per level) with a celebratory **"GROVE GREW!"** level-up dialog.
- 🌗 **Earthy Forest Light & Dark Modes** — Custom `ThemeExtension` (`RoboThemeColors`) featuring warm stone/linen light surfaces and deep forest charcoal dark surfaces, with theme preference saved locally.
- 💾 **Offline Local Persistence** — All quests, total XP, completed count, and theme settings are saved automatically on-device using `shared_preferences`.

---

## 📱 App Screens Overview

| Tab | Screen | Description |
| :--- | :--- | :--- |
| 🏠 **Home** | `HomeScreen` | Displays your current level, XP progress bar, animated Spirit Tree stage, active vs. completed quest counters, and an **Up Next** preview. |
| 📋 **Quests** | `QuestsScreen` | Full task board with **All / Active / Done** filters, difficulty & category badges, star highlights for important quests, and a modal bottom sheet to add new quests. |
| ⏲️ **Focus** | `FocusScreen` | Circular countdown timer with **Start / Pause / Reset** controls, study presets, a custom duration slider (1–60 min), and a `+30 XP` completion reward. |
| 🌿 **Grove** | `ProfileScreen` | Shows lifetime **Total XP** and **Quests Done** stats, the **Grove Evolution Lab** unlocking tree stages, and a **Reset Progress** option. |

---

## 🌿 Spirit Tree Evolution & XP System

### 🌳 Evolution Stages

| Stage | Companion Form | Unlock Requirement | Aura Accent |
| :---: | :--- | :---: | :--- |
| 🌱 **Stage 1** | **Moss Sprout** | Level 1 (`0+ XP`) | Fern Green |
| 🪴 **Stage 2** | **Forest Bonsai** | Level 3 (`200+ XP`) | Warm Sage Green |
| ✨ **Stage 3** | **Sacred Elder** | Level 6 (`500+ XP`) | Amber Blossom Gold |

### ⚡ XP Rewards

| Activity | Category / Difficulty | XP Earned |
| :--- | :--- | :---: |
| 🟢 **Easy Quest** | Study / Coding / Personal | `+10 XP` |
| 🟡 **Medium Quest** | Study / Coding / Personal | `+25 XP` |
| 🔴 **Hard Quest** | Study / Coding / Personal | `+50 XP` |
| ⏱️ **Focus Session** | Completed Study Timer | `+30 XP` |

---

## 🛠️ Tech Stack & Dependencies

- 💙 **Framework:** Flutter (Material 3)
- 🎯 **Language:** Dart (`sdk: ^3.13.4`)
- 📦 **Packages:**
  - `shared_preferences: ^2.5.6` — Local JSON & key-value storage for quests, XP, and theme mode
  - `cupertino_icons: ^1.0.8` — iOS-style icon assets
- 🎨 **Architecture & UI Highlights:**
  - Custom `ThemeExtension<RoboThemeColors>` for seamless Light/Dark Earthy Forest theming
  - Reusable `GlassCard` containers and `AppBackground` transitions
  - Custom `AnimationController`-driven `RobotAvatar` widget for the breathing/floating Spirit Tree stages

---

## 📂 Project Structure

```text
To Do Project (flutter)/
├── 📄 README.md
└── 📁 mobile_app_project/
    ├── 📄 pubspec.yaml
    ├── 📁 lib/
    │   ├── 📄 main.dart                  # App entry point, MainShell, state & persistence
    │   ├── 📁 models/
    │   │   └── 📄 quest.dart             # Quest model, categories, difficulties & JSON serialization
    │   ├── 📁 screens/
    │   │   ├── 📄 home_screen.dart       # Dashboard, Spirit Tree hero card & Up Next preview
    │   │   ├── 📄 quests_screen.dart     # Task list, filters & New Quest bottom sheet
    │   │   ├── 📄 focus_screen.dart      # Pomodoro / custom focus timer (+30 XP)
    │   │   └── 📄 profile_screen.dart    # Stats, Grove Evolution Lab & progress reset
    │   ├── 📁 theme/
    │   │   └── 📄 app_theme.dart         # Light & Dark Earthy Forest ThemeExtension
    │   └── 📁 widgets/
    │       ├── 📄 app_background.dart    # Animated scaffold background wrapper
    │       ├── 📄 glass_card.dart        # Styled hero & standard card container
    │       └── 📄 robot_avatar.dart      # Animated 3-stage Spirit Tree companion
    └── 📁 test/
        └── 📄 widget_test.dart           # Basic widget tests
```

---

## 🚀 Getting Started

### 📋 Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed (Dart `^3.13.4`)
- Android Studio / VS Code / Xcode (depending on your target platform)

### ▶️ Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/devatta7/To-Do-Project-flutter-.git
   cd "To-Do-Project-flutter-/mobile_app_project"
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

---

<div align="center">

Made with 💚 using Flutter — Built as a College Project by **[Mahmoud Atta](https://github.com/devatta7)**

</div>
