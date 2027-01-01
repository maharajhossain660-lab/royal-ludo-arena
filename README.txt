Royal Ludo Arena - Android project (WebView wrapper)

Option A (no Android Studio needed): GitHub Actions
 1. Create a new GitHub repository and upload everything in this folder
    (keep the hidden .github folder).
 2. Open the repo > Actions tab > "Build APK" > wait ~4 minutes.
 3. Download the artifact "RoyalLudoArena-apk" > unzip > app-debug.apk > install on the phone
    (allow "install unknown apps").

Option B: Android Studio
 Open this folder, wait for the Gradle sync, then Build > Build APK(s).

The game itself is app/src/main/assets/index.html (works fully offline).
