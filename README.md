<p align="center">
  <img src=".github/assets/banner.svg" alt="SafeBite: Food label scanning and ingredient analysis prototype" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square" alt="Flutter">
  <img src="https://img.shields.io/badge/OCR-ML_Kit-4285F4?style=flat-square" alt="OCR with ML Kit">
  <img src="https://img.shields.io/badge/ML-TensorFlow_Lite-A3CE63?style=flat-square" alt="TensorFlow Lite">
  <img src="https://img.shields.io/badge/Status-academic_prototype-6B7280?style=flat-square" alt="Academic prototype">
</p>

<p align="center">
  <a href="#preview">Screens</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">Workflow</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#project-structure">Source</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,tensorflow" alt="Technology stack: flutter,dart,firebase,tensorflow">
</p>

**SafeBite** explores food-label scanning with Flutter, OCR and ingredient analysis.
The source includes camera and barcode services, a bundled TensorFlow Lite model,
Firebase authentication and data services, and remote AI integrations.

> [!NOTE]
> Academic team prototype. The source contains these components; end-to-end behavior,
> model accuracy and supported devices still need runtime validation.

<a id="preview"></a>

## 🌿 From a label to a scan history

Sample ingredients and a fictional scan history illustrate the interface. The displayed results are examples and carry no health or allergy assurance.

<table>
  <tr>
    <td align="center" width="20%"><a href=".github/assets/intro.png"><img src=".github/assets/intro.png" alt="Scanning guide" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/review.png"><img src=".github/assets/review.png" alt="Review ingredients" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/detail.png"><img src=".github/assets/detail.png" alt="Scan details" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/insights.png"><img src=".github/assets/insights.png" alt="Weekly trends" width="170"></a></td>
    <td align="center" width="20%"><a href=".github/assets/chat.png"><img src=".github/assets/chat.png" alt="AI assistant" width="170"></a></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Scanning guide</b></sub></td>
    <td align="center"><sub><b>Review ingredients</b></sub></td>
    <td align="center"><sub><b>Scan details</b></sub></td>
    <td align="center"><sub><b>Weekly trends</b></sub></td>
    <td align="center"><sub><b>AI assistant</b></sub></td>
  </tr>
</table>

<a id="features"></a>

## ✨ Features

| Area | In the source |
| --- | --- |
| 📷 **Capture** | Camera and image selection for product labels |
| 🔎 **Read** | ML Kit text recognition and barcode scanning services |
| 🧠 **Analyze** | Bundled model, vocabulary and labels, plus ingredient-processing logic |
| 💬 **Ask** | Groq and Gemini service integrations |
| 🗂️ **Review** | Scan history, result screens and a personal dashboard |
| 👤 **Account** | Firebase authentication, profile and storage services |

<a id="how-it-works"></a>

## 🧭 How it works

```mermaid
flowchart LR
  A["Capture a label"] --> B["Extract text<br/>or scan a barcode"]
  B --> C["Ingredient analysis"]
  C --> D["Read the result"]
  D --> E["Review scan history"]
```

This is the intended product flow. Local model inference and remote AI are separate
components; a bundled model does not make the entire app offline.

<a id="getting-started"></a>

## 🚀 Getting started

These steps target Android. Install Flutter with Dart 3.9 or later in the Dart
3.x series, as required by [`pubspec.yaml`](mobile_app/pubspec.yaml). Set up the
Android SDK and start an emulator or connect a device running Android 8.0
(API 26) or later.

```sh
git clone https://github.com/justinbiahoi05/SafeBite.git
cd SafeBite
cd mobile_app
flutter doctor
flutter pub get
```

### Configure Firebase

Create or select a Firebase project you can manage. Enable Email/Password in
Firebase Authentication, and set up Cloud Firestore and Cloud Storage for profiles
and scan history. To test Google sign-in, enable the Google provider and register
the Android debug signing certificate's SHA-1 in Firebase.

Install the Firebase CLI and FlutterFire CLI using the
[Firebase setup guide](https://firebase.google.com/docs/flutter/setup). Run these
commands from `mobile_app/` and select your own project:

```sh
firebase login
flutterfire configure --platforms=android
```

Check that `lib/firebase_options.dart` and `android/app/google-services.json`
point to the same Firebase project and that the Android app registration uses
the package name `com.example.mobile_app`.

### Configure Groq and run the app

The current checkout references `Secrets.groqApiKey` in the
[registered service](mobile_app/lib/src/core/data/remote/services/groq_service.dart)
and in a [second service file](mobile_app/lib/services/groq_service.dart).
For local development, replace both references in your working copy with
`const String.fromEnvironment('GROQ_API_KEY')`. Keep API keys out of Git and use
this configuration only for local testing.

```sh
flutter devices
flutter run -d "DEVICE_ID" --dart-define="GROQ_API_KEY=YOUR_GROQ_API_KEY"
```

Replace `DEVICE_ID` with the Android device ID from `flutter devices` and
`YOUR_GROQ_API_KEY` with your development key.

<details>
<summary>Development checks</summary>

Run from `mobile_app/` after configuring the app:

```sh
flutter analyze
flutter test
```

The bundled assets are declared in `pubspec.yaml`. Keep model evaluation results
separate from UI checks and test the full OCR flow on representative label images.

</details>

<a id="project-structure"></a>

## 🏗️ Project structure

| Path | Contents |
| --- | --- |
| [`mobile_app/lib/main.dart`](mobile_app/lib/main.dart) | Firebase setup, dependency injection and app entry point |
| [`mobile_app/lib/src/modules/`](mobile_app/lib/src/modules/) | Onboarding, authentication, scanning, results and home screens |
| [`mobile_app/lib/src/core/data/remote/services/`](mobile_app/lib/src/core/data/remote/services/) | OCR, barcode, AI, history and profile services |
| [`mobile_app/assets/ai/`](mobile_app/assets/ai/) | TensorFlow Lite model, vocabulary, labels and ingredient data |

## 🚧 Limitations

OCR depends on lighting, image quality, language and label formatting. Ingredient
assessments are experimental and are not medical advice or an allergy-safety guarantee.
Model provenance, evaluation results and individual team contributions should be
documented before making performance or ownership claims.
