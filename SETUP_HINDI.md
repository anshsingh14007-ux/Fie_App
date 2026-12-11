# FIE App का APK बनाने का आसान तरीका (बिना PC / बिना Android Studio)

आपका **FIE लोगो** इस प्रोजेक्ट में पहले से लग चुका है और ऑटो-APK बिल्डर (`.github/workflows/build-apk.yml`) भी जुड़ चुका है।

## `google-services.json` क्या है और 2 मिनट में कैसे बनाएं?

आपके ऐप में **Login, Chatting, Photos और Calling** को सेव करने के लिए Google का फ़्री सर्वर (**Firebase**) इस्तेमाल होता है। `google-services.json` बस उस सर्वर की चाबी (config file) है:

1. अपने फ़ोन या कंप्यूटर के ब्राउज़र में खोलें: `https://console.firebase.google.com`
2. अपने Gmail से लॉगिन करें और **Create a project** → नाम रखें `FIE` → Continue → Create Project।
3. प्रोजेक्ट खुलने पर **Android आइकन** पर क्लिक करें।
4. **Android package name** में बिल्कुल यही लिखें: `com.fie.app` (और debug के लिए चाहें तो `com.fie.app.debug` भी बाद में जोड़ सकते हैं) → **Register app** पर क्लिक करें।
5. अगले स्टेप में **Download google-services.json** बटन दिखेगा — उस पर क्लिक करके फ़ाइल डाउनलोड कर लें।
6. Firebase के बाईं तरफ के मेन्यू में ये 3 चीज़ें **Enable (Get Started)** कर दें:
   - **Authentication** → Email/Password और Phone ऑन करें।
   - **Firestore Database** → Create database करें।
   - **Storage** → Get Started करें।

## फ़्री में `.apk` कैसे डाउनलोड करें (GitHub Actions से)

1. `https://github.com` पर फ़्री अकाउंट बनाएं और एक **New Private Repository** बनाएं (नाम: `FIE-App`)।
2. इस `FIE` फ़ोल्डर की सारी फ़ाइलें उस रिपॉज़िटरी में अपलोड करें।
3. रिपॉज़िटरी के `app/` फ़ोल्डर के अंदर अपनी डाउनलोड की हुई **`google-services.json`** फ़ाइल अपलोड करें।
4. ऊपर **Actions** टैब में जाएं → **Build FIE Android APK** → **Run workflow** दबाएं।
5. 3–5 मिनट में हरा टिक (✅) आ जाएगा। उस पर क्लिक करें और नीचे **Artifacts → FIE-Android-APK** से अपनी **`.apk`** फ़ाइल डाउनलोड करके फ़ोन में इंस्टॉल कर लें!
