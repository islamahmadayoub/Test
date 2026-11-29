# Reading Tracker (Android)

A simple Android app for tracking where you stopped in each book.

- Choose who's reading when the app opens (no passwords), or add a new reader.
  Use **Switch** (or the back button) to change readers.
- Add a book with its name, a category and a photo (camera or gallery).
- Categories: a list of common ones (Fiction, Entertainment, History, Religion, …),
  plus **+ Add new category…** to create your own.
- Update the page you stopped at; the list shows each book's page, newest first.
- Filter a reader's books by category.

Everything is stored on the phone. Uninstalling the app deletes its data.

## Install

Download [`dist/ReadingTracker.apk`](dist/ReadingTracker.apk) to the phone, open it, and
allow installing from that source when Android asks. Requires Android 8.0 or newer.

## Build

```sh
cd android
./gradlew assembleRelease   # needs the Android SDK (platform 35, build-tools 35)
cp app/build/outputs/apk/release/app-release.apk ../dist/ReadingTracker.apk
```

The UI lives in `android/app/src/main/assets/index.html` and runs in a WebView hosted by
`MainActivity.java`. New builds are signed with `android/keystore/reading-tracker.keystore`
so they install over the previous version without losing data. Keep that file.
