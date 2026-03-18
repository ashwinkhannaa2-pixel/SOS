# APK Build Instructions

## Current Situation
The automated build is encountering Gradle configuration issues. Here are manual steps to build the APK:

## Method 1: Build via Android Studio (Recommended)

1. **Open Android Studio**
2. **Open the project**: `c:\Users\Pranesh\Downloads\sos app\android`
3. **Let Gradle sync** (wait for "Gradle build finished" in bottom status bar)
4. **Build APK**:
   - Go to: `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
5. **Find APK**: 
   - Click "locate" in the notification, or
   - Navigate to: `c:\Users\Pranesh\Downloads\sos app\build\app\outputs\apk\debug\app-debug.apk`

## Method 2: Fix Gradle and Build via Flutter

### Step 1: Update Gradle Wrapper
```bash
cd "c:\Users\Pranesh\Downloads\sos app\android"
.\gradlew wrapper --gradle-version 8.5
```

### Step 2: Clean and Rebuild
```bash
cd "c:\Users\Pranesh\Downloads\sos app"
flutter clean
flutter pub get
flutter build apk --debug
```

### Step 3: Locate APK
The APK will be at:
```
c:\Users\Pranesh\Downloads\sos app\build\app\outputs\flutter-apk\app-debug.apk
```

## Method 3: Run Directly on Connected Device

If you have an Android device connected:

```bash
cd "c:\Users\Pranesh\Downloads\sos app"
flutter install
```

This installs directly to your device without creating a standalone APK file.

## Expected APK Location

Once successfully built, the APK will be at one of these locations:

**Debug APK:**
```
c:\Users\Pranesh\Downloads\sos app\build\app\outputs\flutter-apk\app-debug.apk
```

**Release APK** (if you manage to build release):
```
c:\Users\Pranesh\Downloads\sos app\build\app\outputs\flutter-apk\app-release.apk
```

## APK Size

- Debug APK: ~40-60 MB
- Release APK: ~20-30 MB

## Installation

Once you have the APK:

1. **Transfer to Android device** (via USB, email, cloud storage)
2. **Enable "Install from Unknown Sources"** in device settings
3. **Tap the APK file** to install
4. **Grant permissions** when the app requests them

## Troubleshooting

### "Gradle build failed"
- Open project in Android Studio and let it auto-fix issues
- Update Android Gradle Plugin if prompted
- Sync Gradle files

### "Java heap space" error
Add to `android/gradle.properties`:
```
org.gradle.jvmargs=-Xmx2048m -XX:MaxPermSize=512m
```

### Still not working?
You can develop and test using:
```bash
flutter run
```
This runs the app directly on a connected device without building an APK.
