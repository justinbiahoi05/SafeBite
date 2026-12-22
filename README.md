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

The Flutter project lives in [`mobile_app/`](mobile_app/), not the repository root.
Check its [dependencies and SDK constraint](mobile_app/pubspec.yaml) first.

1. Configure Firebase for the device you intend to use; see
   [`firebase_options.dart`](mobile_app/lib/firebase_options.dart).
2. Supply your own remote AI configuration. The current `GroqService` references
   `Secrets.groqApiKey` without importing or defining `Secrets`; resolve that local
   configuration dependency before compiling. Do not commit API keys.
3. From the app directory, install dependencies and select a device:

```sh
cd mobile_app
flutter pub get
flutter run -d <device-id>
```

These are setup steps, not a claim that the current checkout builds unchanged.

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
