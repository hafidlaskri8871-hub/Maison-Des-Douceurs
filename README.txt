Maison Des Douceurs — Android offline project

This is an Android Studio project wrapping the supplied HTML application in a local WebView.
The HTML is bundled in app/src/main/assets/index.html. The app requests no INTERNET permission,
so it does not need a network connection. JavaScript and DOM storage are enabled so the app's
existing localStorage data can be saved on the device.

Build APK:
1. Install Android Studio on a computer.
2. Open this folder (MaisonDesDouceurs-Android) in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the APK at app/build/outputs/apk/debug/app-debug.apk.

Important:
- This package is the Android Studio source project, not a compiled APK.
- The APK must be built with Android Studio/Android SDK.
- App data is stored locally on the phone. Uninstalling the app may erase its data;
  use the app's own backup/export function if available before uninstalling.
