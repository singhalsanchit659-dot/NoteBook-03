# Class Notebook (Android app project)

Files:
- index.html and www/index.html : the app itself (same file)
- package.json, capacitor.config.json : app settings
- .github/workflows/build.yml : tells GitHub to build the APK for you

## Build the APK with GitHub (no Android Studio needed)
1. Put these files in your GitHub repository (Add file > Upload files).
   If you update the app, upload the new index.html (same name replaces the old one).
2. Open the Actions tab and wait for the green tick (5 to 10 minutes).
3. Open the finished build, scroll to Artifacts, download class-notebook-apk.
4. Unzip it, copy app-debug.apk to your phone and install it.
   Uninstall the old version first.

## Using voice typing
Open a topic, tap the microphone icon, allow the microphone, and speak.
Say "full stop", "comma", "question mark" or "new line" for punctuation.
