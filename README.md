# IMDB Movie Review App

A responsive Flutter movie-search application that retrieves metadata from the OMDb API and presents it in mobile and web layouts.

## Features

- Search movies by title
- View plot, cast, year, genre, release, awards, and ratings
- Responsive mobile and desktop layouts
- Animated text and input fields
- BLoC state management
- Sign-in and sign-up screens

## Tech Stack

- Flutter
- Dart
- BLoC
- Dio
- OMDb API
- Google Fonts

## Setup

### Software to install

1. Install Git.
2. Install Flutter stable from https://docs.flutter.dev/get-started/install.
3. Install Android Studio for Android or VS Code for Flutter development.
4. Accept Android licenses:

```bash
flutter doctor --android-licenses
flutter doctor
```

All package dependencies are declared in `pubspec.yaml`; `flutter pub get` downloads them.

### OMDb API key

Create an account/key at the OMDb website, then replace the test key or placeholder in the OMDb request code before searching. Network access is required.

### Run

```bash
cd Imdb_App
flutter pub get
flutter doctor
flutter run
```

For web:

```bash
flutter run -d chrome
```

Add a valid OMDb API key to the request configuration before use.

## Usage

Enter a movie title, submit the search, and review the returned metadata and poster.

## Impact

This project demonstrates API integration, JSON handling, BLoC state transitions, animations, and platform-responsive UI.
