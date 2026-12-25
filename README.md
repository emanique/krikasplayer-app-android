# Stremio Native for Android

A native Stremio client in Kotlin and Jetpack Compose, with ExoPlayer and MPV, and a streaming
server written in Rust inside the app.

It is based on [Stremio Mobile for Android](https://github.com/stremio-native/stremio-android) by
Matthew Shaji (perpetus), whose history is kept in this repository. It is a community project, not
an official Stremio app.

There is a sibling repository for Android TV: https://github.com/emanique/stremio-native-app-androidtv

## Install

On the phone, open [the latest release](https://github.com/emanique/stremio-native-app-android/releases/latest) and get
`...-arm64-v8a-release.apk` (`...-armeabi-v7a-release.apk` on old 32-bit phones).

Android asks once for permission to install apps from that source.

The app looks for new versions in the releases of this repository.

## Streaming server

A new install uses the server inside the app. To use a
[central server](https://github.com/emanique/stremio-native-central-server) instead, go to
Settings > Streaming Server and press "Search for servers on the network", or type its address.

## Build

Needs JDK 21 and the Android SDK (platform 37, NDK 29.0.13846066).

```bash
git clone --recurse-submodules https://github.com/emanique/stremio-native-app-android
cd stremio-native-app-android
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

The server inside the app comes already compiled from
[stremio-native-local-server](https://github.com/emanique/stremio-native-local-server); `server.txt` says which
version. Get it before building the app, otherwise a new install stops at "stream_server JNI library
is unavailable":

```bash
.github/scripts/get-server.sh
```

## Releases

Pushing a tag such as `v1.3.0` builds the app and publishes the signed APKs. It needs three
repository secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD` (of the keystore and
of the key) and `ANDROID_KEY_ALIAS`.

## Folders

- `app/`: the app
- `server.txt`: the version of the streaming server
- `streamio-core-kotlin/`: Kotlin bridge to the Stremio core (submodule)
- `third_party/mpv-android-lib/`: MPV for Android, see its LICENSE
