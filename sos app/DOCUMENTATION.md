# SOS Emergency Alert App - Documentation

## Overview

A voice-activated emergency alert app for Android that automatically sends SMS messages with location and/or makes emergency calls when triggered by a custom voice command.

---

## Features

| Feature | Description |
|---------|-------------|
| **Voice Activation** | Say a custom phrase to trigger SOS |
| **Auto SMS** | Sends SMS with GPS location automatically |
| **Auto Call** | Makes emergency call automatically |
| **Alert Modes** | Choose SMS only, Call only, or Both |
| **Custom Phrase** | Set your own trigger phrase |
| **Background Listening** | Continuous speech recognition |

---

## Requirements

- **Android** 6.0+ (API level 23+)
- **Permissions Required:**
  - `SEND_SMS` - For sending emergency messages
  - `ACCESS_FINE_LOCATION` - For GPS coordinates
  - `RECORD_AUDIO` - For voice recognition
  - `CALL_PHONE` - For automatic calling
  - `INTERNET` - For location services

---

## Installation

1. Download `app-release.apk`
2. Enable "Install from unknown sources" in Settings
3. Install the APK
4. Grant all permissions when prompted

---

## First-Time Setup

1. **Launch App** → Setup screen appears
2. **Enter Emergency Contact** → Phone number with country code
3. **Tap Save** → Redirects to main screen

---

## How to Use

### 1. Set Trigger Phrase
- Default: "help me"
- Enter custom phrase in the text field
- Tap "Save Trigger Phrase"

### 2. Choose Alert Mode
| Mode | Action |
|------|--------|
| SMS Only | Sends SMS with location |
| Call Only | Makes phone call |
| Both | SMS + Call (default) |

### 3. Start Listening
- Tap "Start Listening" button
- App shows green microphone icon
- Say your trigger phrase

### 4. SOS Triggers
When triggered, the app:
1. Gets current GPS location
2. Based on alert mode:
   - **SMS:** Sends message with Google Maps link
   - **Call:** Initiates call to emergency contact
   - **Both:** Does both actions

---

## Project Structure

```
sos_app/
├── lib/
│   ├── main.dart              # App entry point
│   ├── screens/
│   │   ├── main_screen.dart   # Main UI with controls
│   │   └── setup_screen.dart  # First-time setup
│   └── services/
│       ├── call_service.dart     # Phone call functionality
│       ├── location_service.dart # GPS location
│       ├── sms_service.dart      # SMS sending
│       ├── sos_service.dart      # Main SOS logic
│       ├── storage_service.dart  # Shared preferences
│       └── voice_service.dart    # Voice recognition
├── android/
│   └── app/
│       └── src/main/
│           ├── AndroidManifest.xml  # Permissions
│           └── kotlin/.../MainActivity.kt  # Native code
└── pubspec.yaml               # Dependencies
```

---

## Key Files

### `MainActivity.kt` (Native Android)
Handles platform channels for:
- **SMS:** Uses `SmsManager` for automatic sending
- **Speech:** Uses `SpeechRecognizer` for voice input
- **Call:** Uses `ACTION_CALL` intent for automatic dialing

### `sos_service.dart`
Main orchestrator that:
- Initializes voice service
- Handles trigger detection
- Coordinates SMS and call based on alert mode
- Manages cooldown between triggers

### `voice_service.dart`
Platform channel interface for:
- Starting/stopping speech recognition
- Setting custom trigger phrase
- Receiving trigger callbacks

---

## API Reference

### SosService
```dart
SosService.initialize(Function(String) onStatusChanged)
SosService.startListening()
SosService.stopListening()
SosService.setTriggerPhrase(String phrase)
SosService.triggerManually()
```

### CallService
```dart
CallService.makeEmergencyCall(String phoneNumber) → Future<bool>
CallService.requestCallPermission() → Future<bool>
```

### SmsService
```dart
SmsService.sendSms(String phone, String message) → Future<bool>
SmsService.sendSosMessage(String phone, String locationUrl) → Future<bool>
```

### StorageService
```dart
StorageService.saveEmergencyContact(String phone)
StorageService.getEmergencyContact() → Future<String?>
StorageService.saveTriggerPhrase(String phrase)
StorageService.getTriggerPhrase() → Future<String>
StorageService.saveAlertMode(String mode)
StorageService.getAlertMode() → Future<String>
```

---

## Dependencies

```yaml
dependencies:
  shared_preferences: ^2.2.2  # Local storage
  geolocator: ^11.0.0         # GPS location
  permission_handler: ^11.2.0 # Permissions
  url_launcher: ^6.2.5        # Fallback calls
```

---

## Build Commands

```bash
# Run in debug mode
flutter run -d <device_id>

# Build release APK
flutter build apk --release

# APK location
build/app/outputs/flutter-apk/app-release.apk
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Voice not working | Check microphone permission |
| SMS not sending | Check SMS permission + phone number format |
| Call not dialing | Check phone permission |
| Location unavailable | Enable GPS in settings |
| Build fails | Check disk space (need 5+ GB) |

---

## SMS Message Format

```
🆘 SOS! Emergency alert!

I need help! My current location:
https://maps.google.com/?q=LAT,LONG

This is an automated emergency message.
```

---

## Version History

| Version | Changes |
|---------|---------|
| 1.0 | Initial release with shake detection |
| 2.0 | Replaced shake with voice commands |
| 3.0 | Added automatic call functionality |
| 3.1 | Added alert mode selector (SMS/Call/Both) |

---

## License

MIT License - Feel free to modify and distribute.

---

## Contact

For issues or feature requests, contact the developer.
