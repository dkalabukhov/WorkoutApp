# WorkoutApp

A mobile application for creating, managing, and tracking your workout sessions.

WorkoutApp helps you organize your training routine, keep a history of completed workouts, and manage exercises in one place.

## Features

- **Create workouts** — build workout sessions by adding exercises.
- **Manage exercises** — specify exercise names, sets, reps, and weight.
- **Edit workouts** — update previously saved workout sessions.
- **Repeat workouts** — quickly create a new workout based on an existing one.
- **Workout calendar** — view training dates in a calendar.
- **Workout history** — browse saved workouts and review their exercises.
- **Delete workouts** — remove unwanted workout sessions.
- **Local storage** — store workout data locally using SQLite.

## Tech Stack

- [React Native](https://reactnative.dev/) — cross-platform mobile development.
- [Expo](https://expo.dev/) — development and build platform.
- [Expo Router](https://docs.expo.dev/router/introduction/) — file-based navigation.
- [TypeScript](https://www.typescriptlang.org/) — static typing.
- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/) — local database.
- [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/) — animations.
- [React Native Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/) — gesture handling.

## Requirements

- Node.js
- npm
- Expo-compatible development environment

## Installation

Clone the repository:

```bash
git clone https://github.com/dkalabukhov/WorkoutApp.git
cd WorkoutApp
```

Install dependencies:

```bash
npm install
```

## Running the Application

Start the Expo development server:

```bash
npx expo start
```

You can then open the application using:

- **iOS Simulator** — press `i` in the terminal.
- **Android Emulator** — press `a` in the terminal.
- **Expo Go** — scan the QR code with your device.
- **Web** — press `w` in the terminal.

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the Expo development server |
| `npm run ios` | Start the application in the iOS simulator |
| `npm run android` | Start the application in the Android emulator |
| `npm run web` | Start the web version |
| `npm run lint` | Run Expo linting |

TypeScript type checking:

```bash
npx tsc --noEmit
```
