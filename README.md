# FitTrack Pro — Fitness Tracker Android App

A Kotlin-based Android fitness tracker that helps users log workouts, monitor daily activity, track water intake, calculate BMI, and review fitness progress through an interactive dashboard.

Built with **Kotlin, Jetpack Compose, Material 3, MVVM, Room Database, and Firebase**.

![Android](https://img.shields.io/badge/Platform-Android-green)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
![Material 3](https://img.shields.io/badge/Design-Material%203-blueviolet)
![Firebase](https://img.shields.io/badge/Backend-Firebase-orange)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-red)
![Min SDK](https://img.shields.io/badge/Min%20SDK-26-brightgreen)

---

## 🎥 App Demo

<p align="center">
  <img src="docs/demo.gif" width="300" alt="FitTrack Pro app demonstration">
</p>

---

## 📸 App Screenshots

### Authentication & Dashboard

| Splash Screen | Login | Dashboard |
|---|---|---|
| <img src="docs/screenshots/splash.png" width="200" alt="Splash screen"> | <img src="docs/screenshots/login.png" width="200" alt="Login screen"> | <img src="docs/screenshots/dashboard.png" width="200" alt="Dashboard"> |

### Workout & Progress

| Activity Log | Activity History | Progress Analytics |
|---|---|---|
| <img src="docs/screenshots/activity-log.png" width="200" alt="Activity logging"> | <img src="docs/screenshots/activity-history.png" width="200" alt="Activity history"> | <img src="docs/screenshots/progress.png" width="200" alt="Progress analytics"> |

### Fitness & Personalization

| Water Tracker | BMI Calculator | Profile |
|---|---|---|
| <img src="docs/screenshots/water-tracker.png" width="200" alt="Water tracker"> | <img src="docs/screenshots/bmi-calculator.png" width="200" alt="BMI calculator"> | <img src="docs/screenshots/profile.png" width="200" alt="User profile"> |

### Settings & Achievements

| Achievements | Settings | Edit Profile |
|---|---|---|
| <img src="docs/screenshots/achievements.png" width="200" alt="Achievements"> | <img src="docs/screenshots/settings.png" width="200" alt="Settings"> | <img src="docs/screenshots/edit-profile.png" width="200" alt="Edit profile"> |

---

## 💡 About the Project

FitTrack Pro brings everyday fitness activities into one Android application. Users can record workouts, monitor water consumption, review activity statistics, manage personal fitness information, and track progress through a personalized dashboard.

The application combines local data persistence using Room with Firebase services for authentication and selected cloud data synchronization.

### 🎯 Problem It Solves

Maintaining a consistent fitness routine requires users to record activities and monitor their progress.

FitTrack Pro provides a centralized experience for managing workout records, hydration, fitness statistics, and personal goals.

---

## ✨ Key Features

### 🔐 Authentication
- Email and password registration.
- User login and logout.
- Forgot password through email reset.
- Input validation and error messages.
- Personalized account information.

### 🏠 Fitness Dashboard
- Personalized greeting.
- Animated circular step progress indicator.
- Fitness metric cards for steps, calories, workout time, and water.
- Recent activity summary.
- Daily motivational quote.
- Quick access to activity logging.

### 🏋️ Workout & Activity Management
- Support for eight exercise categories:
  - Walking
  - Running
  - Cycling
  - Gym
  - Yoga
  - Swimming
  - HIIT
  - Strength Training
- Record workout name, type, duration, calories, distance, notes, date, and time.
- Search and filter workout records.
- Swipe to delete activities.

### 📊 Progress Analytics
- Total workout count.
- Total calories.
- Longest workout session.
- Average workout duration.
- Weekly steps chart.
- Weekly calorie progress.
- Shortcut to achievements.

### 🏅 Achievements
- Eight achievement categories.
- First Workout.
- 7 Day Streak.
- 10 Workouts.
- 100 Workouts.
- 50,000 Steps.
- Goal Achiever.
- Hydration Hero.
- HIIT Master.
- Visual distinction between locked and unlocked achievements.

### 💧 Water Tracker
- Record daily water intake.
- Add and remove water glasses.
- Animated progress indicator.
- Daily goal completion feedback.
- Visual glass-by-glass progress.

### ⚖️ BMI Calculator
- Enter height and weight.
- Calculate BMI instantly.
- Display BMI results with one decimal place.
- Color-coded BMI categories.
- BMI reference scale.

*BMI is a general screening calculation, not a medical diagnosis.*

### 👤 Profile & Settings
- View user profile information.
- Edit name, height, weight, age, and gender.
- Select a fitness goal.
- Dark mode preference.
- Workout and water reminder preferences.
- Metric and imperial unit preference.
- Logout functionality.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Jetpack Compose | Declarative UI development |
| Material Design 3 | UI components and theming |
| MVVM | Presentation architecture |
| ViewModel | UI state management |
| StateFlow | Reactive state updates |
| Kotlin Coroutines | Asynchronous operations |
| Room Database | Local data persistence |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud data synchronization |
| Navigation Compose | Screen navigation |
| Coil | Image loading |
| DataStore | Persistent application preferences |
| Lottie | Animation dependency |

---

## 🏗️ Architecture

The application follows the MVVM architectural pattern to separate UI presentation, state management, and data operations.

### Architecture Overview

```text
                 UI Layer
                    |
                    v
                ViewModel
                    |
             StateFlow / UI State
                    |
                    v
                Repository
                    |
          ---------------------
          |                   |
          v                   v
     Room Database       Firebase Services
     (Local Storage)     (Cloud Services)
```

The repository layer coordinates data operations between the local database and Firebase services.

### Project Structure

```text
FitTrackPro/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── README.md
└── app/
    ├── build.gradle.kts
    ├── src/main/
    │   ├── AndroidManifest.xml
    │   ├── res/
    │   │   ├── values/
    │   │   └── font/
    │   └── java/com/fittrack/pro/
    │       ├── MainActivity.kt
    │       ├── data/
    │       │   ├── database/
    │       │   │   ├── entity/
    │       │   │   ├── dao/
    │       │   │   └── FitTrackDatabase.kt
    │       │   └── repository/
    │       │       └── Repositories.kt
    │       ├── viewmodel/
    │       │   └── ViewModels.kt
    │       ├── ui/
    │       │   ├── theme/
    │       │   ├── navigation/
    │       │   ├── components/
    │       │   └── screens/
    │       │       ├── splash/
    │       │       ├── auth/
    │       │       ├── dashboard/
    │       │       ├── activity/
    │       │       ├── progress/
    │       │       └── profile/
    │       └── utils/
    │           └── Utils.kt
```

*This structure reflects the organization documented for the project; update it if the actual source tree differs.*

---

## 🧠 Technical Highlights

### 1. MVVM Architecture
Separates UI screens, ViewModels, and data operations to improve code organization and maintainability.

### 2. Local Data Persistence
Room Database provides local storage for supported application data.

### 3. Firebase Integration
Firebase Authentication handles account-related operations, while Firestore supports synchronization of selected data.

### 4. Reactive UI
StateFlow and Kotlin Coroutines support observable UI state and asynchronous operations.

### 5. Reusable Compose Components
Jetpack Compose and Material 3 support reusable UI components, consistent styling, and interactive screen layouts.

### 6. Fitness Progress Visualization
Circular progress indicators, metric cards, and weekly charts present activity information in an accessible format.

---

## ⚙️ Requirements

- Android Studio Hedgehog or newer.
- JDK 17.
- Kotlin 2.0.0.
- Minimum Android version: Android 8.0 (API 26).
- Firebase project for authentication and Firestore functionality.

---

## 🚀 How to Build and Run

### 1. Clone the Repository

```bash
git clone https://github.com/malikawaisabbas7/Fitness-Tracker-App.git
cd Fitness-Tracker-App
```

### 2. Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android application using the package name `com.fittrack.pro`.
3. Download your `google-services.json` file.
4. Place it inside the `app/` directory.
5. Enable Email/Password authentication.
6. Configure Cloud Firestore and its security rules.

**Important:** Do not use open test-mode Firestore rules for a production deployment.

### 3. Configure Poppins Fonts

If the font files are not already included, download Poppins from [Google Fonts](https://fonts.google.com/specimen/Poppins).

Add the required font files to:

```text
app/src/main/res/font/
```

Expected filenames:

```text
poppins_regular.ttf
poppins_medium.ttf
poppins_semibold.ttf
poppins_bold.ttf
```

### 4. Open and Run

1. Open the project in Android Studio.
2. Allow Gradle synchronization to complete.
3. Connect an Android device or start an emulator.
4. Run the application.

To build a debug APK on Windows:

```powershell
.\gradlew.bat assembleDebug
```

On macOS or Linux:

```bash
./gradlew assembleDebug
```

---

## 📌 Implementation Scope

The project documents the following functionality and integrations:

| Area | Documented functionality |
|---|---|
| Authentication | Firebase email/password authentication |
| Workout management | Create, search, and delete workout records |
| Dashboard | Activity metrics and progress indicators |
| Water tracking | Daily water intake recording |
| BMI | Height and weight-based calculation |
| Analytics | Workout statistics and weekly charts |
| Achievements | Fitness achievement badges |
| Local storage | Room Database |
| Cloud services | Firebase Authentication and Firestore |
| Preferences | DataStore-based settings |
| Animations | Compose animations; Lottie assets may require additional configuration |

Verify each feature against the current implementation before describing it as fully tested or production-ready.

---

## 🎓 Internship Project

| Detail | Information |
|---|---|
| Organization | CodeAlpha |
| Domain | Android App Development |
| Project | Fitness Tracker App |
| Duration | July 2025 |

---

## 👨‍💻 Developer

**Awais Abbas**  
Android Developer | Kotlin

- GitHub: [malikawaisabbas7](https://github.com/malikawaisabbas7)
- LinkedIn: [Awais Abbas](https://www.linkedin.com/in/awaisabbas7/)
- Portfolio: [awaisabbas.vercel.app](https://awaisabbas.vercel.app/)

---

## 🤝 Need a Custom Android App Built?

Looking for a native Android application with a modern interface, structured architecture, and reliable functionality?

Feel free to connect with me to discuss your Android development project.

---

**Built with ❤️ during the CodeAlpha Android Development Internship.**
