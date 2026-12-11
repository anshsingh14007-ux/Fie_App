# FIE — Private Android Chatting App (Kotlin + Jetpack Compose + Firebase + WebRTC)

Complete native Android Studio project targeting Android 8.0+ (`minSdk = 26`, `targetSdk = 35`) with Pure Dark Black default theme (`#000000`), Instagram-inspired 1-to-1 private messaging, Dial Pad launcher, Firebase backend, and WebRTC voice/video calls.

## 1. Project Folder Structure

```text
FIE/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── firestore.rules
├── storage.rules
├── firestore.indexes.json
└── app/
    ├── build.gradle.kts
    ├── google-services.json.template
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── res/
        │   ├── drawable/ic_fie_logo.xml
        │   ├── mipmap-anydpi-v26/ic_launcher.xml
        │   ├── values/{strings.xml, themes.xml}
        │   └── xml/file_paths.xml
        └── java/com/fie/app/
            ├── FieApplication.kt
            ├── MainActivity.kt
            ├── di/AppContainer.kt
            ├── data/
            │   ├── local/{PinSecurityManager.kt, ThemePreferences.kt}
            │   ├── model/{User.kt, Chat.kt, Message.kt, FriendRequest.kt, CallSession.kt}
            │   └── repository/{AuthRepository.kt, UserRepository.kt, FriendRepository.kt, ChatRepository.kt, CallRepository.kt, MusicCatalogRepository.kt}
            ├── webrtc/{WebRtcConfig.kt, WebRtcClient.kt}
            ├── service/FieFirebaseMessagingService.kt
            └── ui/
                ├── theme/Theme.kt
                ├── components/FieComponents.kt
                ├── navigation/FieNavGraph.kt
                └── screens/
                    ├── dialpad/DialPadScreen.kt
                    ├── camera/CameraShortcutScreen.kt
                    ├── auth/{AuthViewModel.kt, AuthScreens.kt}
                    ├── home/HomeScreen.kt
                    ├── search/SearchScreen.kt
                    ├── chats/{ChatListScreen.kt, ChatDetailScreen.kt}
                    ├── profile/{ProfileScreen.kt, EditProfileScreen.kt}
                    ├── calls/CallScreens.kt
                    └── settings/SettingsScreen.kt
```

## 2. Cloud Firestore Database Structure

- `usernames/{usernameLower}` → `{ uid, email }` (enforces globally unique usernames via Firestore transactions)
- `users/{uid}` → Profile, 150-char bio, `photoUrl`, `isOnline`, `lastSeen`, `instagramHandle`, `socialLinks`, `profileSong`, `privacy`, `blockedUsers`, `friends`, `fcmToken`
- `friend_requests/{fromUid_toUid}` → `{ requestId, fromUid, toUid, status, createdAt }`
- `chats/{uidA_uidB}` → Strictly 2 participants (1-to-1 only), `lastMessage`, `unreadCounts`, `pinnedBy`, `mutedBy`, `markedUnreadBy`, `typingUsers`, `isMessageRequest`
  - `chats/{chatId}/messages/{messageId}` → Text, media, voice, document, GIF, sticker, location, reply, forward, reactions (`❤️ 😂 👍 😮 😢 🔥`), `status` (`SENT`, `DELIVERED`, `SEEN`), `deletedForUsers`, `deletedForEveryone`
- `calls/{callId}` → WebRTC SDP offer/answer, call status, call history
  - `calls/{callId}/offerCandidates/{id}` & `answerCandidates/{id}` → ICE candidates
- `reports/{reportId}` → Write-only user abuse reports

## 3. External Credentials & Configuration Required

No secrets or Firebase Admin keys are embedded in this project. Before building your APK, configure the following:

1. **Firebase Project (`app/google-services.json`)**
   - Create a project in [Firebase Console](https://console.firebase.google.com/).
   - Add an Android app with package name `com.fie.app` (and `com.fie.app.debug` if building debug).
   - Download `google-services.json` and place it at `app/google-services.json`.
   - Enable **Authentication** → Email/Password and Phone (add your SHA-1 / SHA-256 fingerprints for SMS OTP).
   - Enable **Cloud Firestore**, **Firebase Storage**, and **Cloud Messaging**.
   - Deploy security rules and indexes via Firebase CLI:
     ```bash
     firebase deploy --only firestore:rules,firestore:indexes,storage
     ```
2. **Replace the FIE Logo**
   - Replace `app/src/main/res/drawable/ic_fie_logo.xml` with your supplied FIE logo PNG (`ic_fie_logo.png`) or vector drawable.
3. **WebRTC TURN Server (Required for reliable calls over cellular/NAT)**
   - Set `TURN_SERVER_URL`, `TURN_USERNAME`, and `TURN_CREDENTIAL` in `app/build.gradle.kts` (e.g., coturn, Metered, or Twilio NTS). Without TURN, calls fall back to Google STUN and display an honest notice on the call screen.
4. **Licensed Music Catalog API (Optional — Local Phone Audio Upload works out of the box)**
   - Set `MUSIC_CATALOG_API_URL` and `MUSIC_CATALOG_API_KEY` in `app/build.gradle.kts` to connect your licensed music catalog provider (e.g., Jamendo). Until configured, the catalog search honestly reports that credentials are required.
5. **FCM Push Trigger (Cloud Function)**
   - Client token sync and notification sound/vibration preferences are built in. To trigger background pushes automatically when a new message or call document is created, deploy a small Firebase Cloud Function on `chats/{chatId}/messages/{messageId}` and `calls/{callId}` using the Firebase Admin SDK on your server (never inside the Android app).

## 4. Building an Installable APK (Without Google Play Store)

1. Open the `FIE/` folder in **Android Studio Ladybug (2024.2+)** with JDK 17.
2. Add `app/google-services.json` and let Gradle Sync finish.
3. **Debug APK (Quick Testing):**
   - Menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   - Or CLI: `./gradlew assembleDebug`
   - Output: `app/build/outputs/apk/debug/app-debug.apk`
4. **Signed Release APK (For Direct Sideloading on Android Phones):**
   - Menu: **Build → Generate Signed App Bundle or APK → APK**
   - Create a new `.jks` keystore, choose `release`, check both V1 & V2 signatures, and build.
   - Output: `app/build/outputs/apk/release/app-release.apk`
5. Transfer the `.apk` to any Android 8.0+ phone, allow *Install unknown apps*, and install.
