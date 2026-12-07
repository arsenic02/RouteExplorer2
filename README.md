# RouteExplorer2

An Android application for discovering and sharing interesting places to run, walk, cycle, or drive. Users can pin places on a map, upload photos, rate and review locations, and get notified when they are near a saved spot.

RouteExplorer2 was built as a university project for the course **Razvoj mobilnih aplikacija i servisa (RMAS)** — *Mobile Application and Service Development*.

## Features

- **Authentication** — Email/password sign-up and login powered by Firebase Authentication, with a terms-and-conditions flow.
- **Interactive map** — Google Maps rendered with Jetpack Compose, using custom markers for each place.
- **Places** — Create places from the map, browse a list of places, and open a detailed view for each one.
- **Filtering** — Filter places by distance and by activity/vehicle type (run, walk, car, motorcycle, bicycle, …).
- **Reviews & ratings** — Leave a rating and comment on a place; view the average rating and review count.
- **Photos** — Pick an image from the gallery and upload it to Firebase Storage; photos are loaded with Coil.
- **Leaderboard** — Ranking of users based on an in-app score.
- **Nearby places detection** — A foreground location service that watches the user's position and posts a notification when a saved place is within 10 km.

## Screens

| Screen | Description |
| --- | --- |
| Login | Sign in with email and password |
| Sign Up | Register a new account and accept terms |
| Home (Map) | Google Map with markers, add-place and filter modals |
| Place | Details of a single place, reviews and photo |
| Places | Scrollable list of all places |
| Leaderboard | Users ranked by score |

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Architecture:** MVVM + Repository pattern
- **Navigation:** Navigation Compose
- **Backend:** Firebase Authentication, Cloud Firestore, Firebase Storage
- **Maps & location:** Google Maps Compose, Play Services Location
- **Images:** Coil
- **Async:** Kotlin Coroutines & Flow
- **Build:** Gradle (Kotlin DSL) with version catalog

| Tool | Version |
| --- | --- |
| Android Gradle Plugin | 8.3.0 |
| Kotlin | 1.9.0 |
| compileSdk / targetSdk | 34 |
| minSdk | 24 |

## Architecture

The app follows MVVM with a repository layer and a manual dependency container:

```
UI (Compose screens)
        │
   ViewModels            ── HomeViewModel, LoginViewModel, SignupViewModel,
        │                    MarkerViewModel, PlaceViewModel, UserViewModel
   Repositories          ── UserRepository, MarkerRepository, PlaceRepository
        │
   Firebase / Services   ── Auth, Firestore, Storage, FusedLocationProvider
```

- **ViewModels** hold and expose UI state and call repositories.
- **Repositories** encapsulate all Firebase access.
- **DefaultAppContainer** builds and provides repositories and clients (manual DI).
- **NearbyPlacesDetection** is a foreground `Service` that reacts to location updates.

## Project Structure

```
app/src/main/java/com/example/routeexplorer2/
├── MainActivity.kt              # Entry point, wires ViewModels
├── RouteExplorer.kt             # Navigation graph (NavHost)
├── LoginFlowApp.kt              # Application class, holds the container
├── components/                  # Reusable Compose components
├── data/
│   ├── DefaultAppContainer.kt   # Manual DI container
│   ├── model/                   # User, Place, Review, LocationData
│   ├── repository/              # Firebase data sources
│   └── services/                # Nearby places foreground service
├── screens/                     # Login, SignUp, Map, Place, Places, Leaderboard
├── ui/theme/                    # Colors, typography, theme
├── utils/                       # Location client, helpers
└── viewModels/                  # MVVM ViewModels
```

## Getting Started

### Prerequisites

- Android Studio (Ladybug or newer recommended)
- JDK 17
- An Android device or emulator running Android 7.0 (API 24) or higher
- A Google account for Firebase and Google Maps

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/arsenic02/RouteExplorer2.git
   ```

2. Open the project in Android Studio and let Gradle sync.

3. Provide the Google Maps API key. The manifest reads `${MAPS_API_KEY}`, which is resolved by the *secrets* Gradle plugin. Add the following line to `local.properties` in the project root:

   ```properties
   MAPS_API_KEY=YOUR_GOOGLE_MAPS_API_KEY
   ```

4. (Optional) Replace `app/google-services.json` with the configuration file from your own Firebase project if you want to use your own backend.

5. Build and run:

   ```bash
   ./gradlew assembleDebug
   ```

   or press **Run** in Android Studio.

## Permissions

The app requests the following runtime permissions:

- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` — map and nearby places detection
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_LOCATION` — nearby places background service
- `POST_NOTIFICATIONS` — nearby place notifications
- `INTERNET` — Firebase and Google Maps
- `READ_EXTERNAL_STORAGE` — picking place photos

## Notes

- This repository is a student project and is kept for educational and portfolio purposes.
- You must supply your own Google Maps API key before the map will render.
