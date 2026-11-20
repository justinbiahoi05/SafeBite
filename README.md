# SafeBite — Food Ingredient Analysis Prototype

> Academic mobile application project exploring ingredient recognition through OCR and AI-assisted analysis.

**Reported stack:** Flutter · Dart · OCR / Google ML Kit · Firebase · TensorFlow Lite (model integration to verify)

## Overview

SafeBite investigates how a mobile app can help users inspect food-ingredient information from product labels. The project combines a Flutter interface, optical character recognition (OCR), and an AI-related analysis workflow.

**Project status:** Academic team project / prototype. Implemented behavior, trained models, and personalized advisory features must be verified against the current source before being described as fully delivered.

## Scope

- Capture or select product-label images in a mobile UI.
- Extract ingredient text with OCR as part of the intended workflow.
- Explore ingredient classification and food-information presentation.
- Investigate Firebase-backed app data and optional on-device ML components.

## Intended processing flow

```mermaid
flowchart LR
    IMG[Product label photo] --> OCR[OCR text extraction]
    OCR --> PARSE[Ingredient text processing]
    PARSE --> ANALYSIS[Analysis / classification workflow]
    ANALYSIS --> UI[Flutter result screen]
```

This is a **project workflow overview**, not a claim that every stage is operational in the latest commit.

## Current code and setup

See the [repository](https://github.com/justinbiahoi05/SafeBite) for the Flutter source and any actual setup instructions. Before running:

1. Check the project's `pubspec.yaml` and platform configuration.
2. Configure Firebase only if the code path currently uses it; do not commit live keys or service credentials.
3. Run `flutter pub get` and `flutter run` from the directory containing the Flutter app.
4. Validate OCR extraction and analysis on a small, documented test set before claiming accuracy.

## Evidence to add

- Screenshots of image input, detected ingredients and result states.
- A table distinguishing **implemented**, **experimental**, and **planned** features.
- Model/dataset provenance, evaluation methodology and limitations.
- Clear attribution of each team member's contributions.

## Limitations

OCR performance depends on image quality, lighting, language and label formatting. AI-generated ingredient assessments should not be represented as medical or allergy-safety guarantees without robust validation.

## Project context

Academic team project. No course report or current source-code inspection was available for this draft, so feature-delivery claims are deliberately conservative.
