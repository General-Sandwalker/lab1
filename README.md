# Cross-Platform Mobile App Development Tutorial (React Native and Flutter Side by Side)

This workspace contains starter projects and tutorial material to build the same Notes app in both React Native (Expo) and Flutter.

Folders:
- `react-native-notes` - Expo React Native starter
- `flutter-notes` - Flutter starter

Getting started

React Native (Expo)
1. Ensure Node.js and npm are installed.
2. Install Expo CLI if you don't have it: `npm install -g expo-cli`.
3. Open a terminal in `react-native-notes` and run:

```bash
npm install
expo start
```

Flutter
1. Install the Flutter SDK and add it to your PATH. Follow https://flutter.dev/docs/get-started/install.
2. In `flutter-notes` run:

```bash
flutter pub get
flutter run
```

What is included
- Minimal working examples for both frameworks implementing a Notes app home screen and notes list with add/edit/delete functionality.
- Components are split into logical files under `components/` and `screens/`.

Next steps
- Integrate persistent storage (e.g., Appwrite) and add authentication.
- Expand the tutorial content in `TUTORIAL.md`.
