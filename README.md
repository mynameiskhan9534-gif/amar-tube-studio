# AmarTube

Firebase-backed Bengali video-sharing starter, with a browser app and an Android WebView wrapper.

## Firebase setup

1. Create a Firebase project and register a Web app.
2. Enable **Authentication → Sign-in method → Anonymous**.
3. Create a Cloud Firestore database and enable Firebase Storage.
4. Publish `firestore.rules` in Firestore Rules and `storage.rules` in Storage Rules.
5. In `android/app/src/main/assets/index.html`, replace the five `YOUR_...` values in `firebaseConfig` with the Web app config from Firebase Console.
6. Add `localhost` (for local web testing) and your production domain to Firebase Authentication's authorized domains.

Firebase config is public client configuration, not a server secret. Keep access controlled with the supplied Firebase rules and Firebase App Check before public launch.

## Run the web app locally

Serve `android/app/src/main/assets` over HTTP (ES modules and Firebase require a web origin):

```sh
cd android/app/src/main/assets
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. Without Firebase config, the app opens in demo mode with sample videos; uploads, saved comments and synchronized chat require Firebase setup.

## Build the Android app

Open the `android` directory in Android Studio and let it sync Gradle, then run the `app` configuration or build an APK. Java 17 and Android SDK 35 are required. The wrapper loads the same `index.html` from app assets and supports selecting a video from device storage.

## Scope and limitations

Video uploads, video listing, comments, likes and live chat use Firebase. Profile subscriptions, playlist and star/reward balance are local to the current device and are demo-only; star gifts do not transfer value. The Live tab plays a sample recording, not an actual broadcast. Real user accounts, moderation, transcoding, and live streaming need additional backend services.
