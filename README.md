# Superheroes

Flutter application with hero search, biographies, statistics and local favorites.

## Android debug build

Use Flutter 3.50.3 or compatible Flutter stable, Android SDK and Java 17.
Create a local `.env` from `.env.example` and set your Superhero API token; never commit the real token.

```sh
cp -n .env.example .env
flutter pub get
flutter build apk --debug
```

Open the root project folder in Android Studio with the Flutter plugin enabled.
The APK built by CI contains an empty API token for compilation verification only. Live requests need your own API token.
The iOS, macOS, Linux, Windows and web scaffolding is retained from the project archives; only Android is checked by the CI workflow.
