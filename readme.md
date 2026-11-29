# SIC-25-26-TeamXX

## Capstone Project: AI Mobile Security Threat Analyzer

**Project ID:** [Insert Project ID]

------------------------------------------------------------------------

## Project Objective

The objective of this project is to design and develop an educational and research-oriented **AI Mobile Security Threat Analyzer** that statically inspects Android Application Packages (`.apk`) without installing or executing them. The system aims to help users understand the permissions an Android application requests, identify static references to sensitive system APIs, and evaluate permission patterns using on-device machine learning models.

The proposed system leverages Artificial Intelligence, static bytecode/manifest inspection, and lightweight edge inference (ONNX Runtime) to classify APK permission profiles against historical research datasets while maintaining user privacy through local, offline analysis.

> **Disclaimer:** This project is an academic research and demonstration prototype, **not** a validated commercial antivirus product. Model predictions represent similarity to historical dataset labels rather than proof of malware or guaranteed safety.

## Project Description

The **AI Mobile Security Threat Analyzer** is a mobile security research application built for Android devices that performs static analysis on user-selected `.apk` files.

When a user selects an APK file via the Android document picker, the application copies it to a temporary cache, inspects its metadata without installation, and automatically cleans up the temporary file afterward. Specifically, the system performs three distinct diagnostic checks:

1. **Permission Extraction & Matching:** Reads requested permissions via Android `PackageManager` and matches them against known feature schemas from the **TUANDROMD** ($214$ permission features) and **MH-100K** ($166$ normalized permission features) datasets.
2. **On-Device AI Permission Classification:** Converts extracted binary ($0/1$) permission vectors into an input tensor for a Random Forest model converted to ONNX format (`MH100K_demo_permissions.onnx`) to predict historical scanner-detection categories directly on the smartphone.
3. **Static DEX API Reference Inspection:** Scans `classes.dex` / `classesN.dex` method identifiers for $27$ security-relevant Android and Java API calls (such as dynamic code loading, reflection, cryptography, SMS, and runtime command execution).

Additionally, the app includes an isolated model self-test module (`TUANDROMD_android.onnx`) to verify end-to-end on-device ONNX inference using a saved $241$-feature benchmark sample.

## Technologies Used

### Programming Languages

-   Python (Data preprocessing, model training, ONNX conversion, and validation)
-   Kotlin (Android application development, static APK/DEX parsing, and UI)

### Libraries & Frameworks

-   Pandas & NumPy (Dataset filtering, feature vectorization, and array checks)
-   Scikit-learn (Random Forest training, `GroupShuffleSplit`, and evaluation metrics)
-   Joblib (Model serialization)
-   skl2onnx & ONNX (Model conversion and parity verification)
-   ONNX Runtime Android (`1.31.1`) (On-device mobile ML inference)
-   Jetpack Compose & Android SDK (Modern declarative mobile UI and `PackageManager` APIs)

### AI/ML Techniques

-   Static Android APK Feature Extraction (Manifest permissions & DEX method identifiers)
-   Supervised Classification using Random Forest Classifier ($60$-tree MH100K model & $100$-tree TUANDROMD model)
-   Group-Aware Train/Test Splitting (`GroupShuffleSplit`) to prevent duplicate feature/package leakage
-   Cross-Platform Edge Inference via ONNX conversion

### Hardware / Execution Environment

-   Google Colab (Cloud environment for Python dataset processing and model training)
-   Android Studio & Gradle (Build environment targeting Android SDK 36 / min SDK 31)
-   Physical Android Smartphone (ARM64 device for real-world static APK testing; no external IoT sensors required)

### Frontend

-   Android Mobile Application built with Kotlin and Jetpack Compose

### Backend

-   Python Machine Learning Pipeline (Training & ONNX export)
-   On-Device Inference Engine powered by ONNX Runtime Android

### Datasets & Storage

-   **MH-100K Dataset (`MH100K_permission_data.npz`):** $101,934$ rows ($90,769$ retained after threshold filtering) with $166$ binary permission features
-   **TUANDROMD Dataset (`TUANDROMD.csv`):** $4,464$ labeled rows with $241$ features ($214$ permissions + $27$ APIs)
-   ONNX (`.onnx`), JSON (`.json`), and XML assets bundled locally within the APK

### Deployment

-   GitHub (Source code and documentation repository)
-   Android Debug APK (`app-debug.apk`) for local on-device execution

## Expected Outcomes

1.  Safe static inspection of user-selected Android `.apk` files without installation or execution.
2.  Accurate extraction and normalization of requested Android permissions from `AndroidManifest.xml`.
3.  On-device classification of APK permission profiles using an embedded ONNX Random Forest model ($81.02\%$ historical test split accuracy on MH100K proxy labels; $98.38\%$ historical split accuracy on TUANDROMD).
4.  Identification of $27$ security-sensitive static API references within DEX bytecode method tables.
5.  Verified parity between Python `scikit-learn` predictions and mobile `ONNX Runtime` outputs.
6.  Interactive mobile dashboard displaying permission counts, matched feature names, API diagnostics, and research category predictions.

## Team Member Details

| S.No. | Name of Members | SIC ID | Email ID (GitHub) | Role in Project | Primary Skills |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Kamal Kumar | [Enter SIC ID] | [Enter Email ID] | Team Leader | Python, Kotlin, Android Development, ML |
| 2 | Tanisha | [Enter SIC ID] | [Enter Email ID] | Data Lead | Python, Pandas, NumPy, Data Preprocessing |
| 3 | Shubham | [Enter SIC ID] | [Enter Email ID] | Data Model Builder | Python, Scikit-learn, Random Forest, ONNX |
| 4 | Palak | [Enter SIC ID] | [Enter Email ID] | Presentation and Demo | Python, Technical Documentation, Presentation |

## Key Features

1.  **Zero-Execution Static Analysis:** Inspects APKs safely from temporary storage and deletes cached copies immediately after analysis.
2.  **On-Device Edge AI Inference:** Runs trained Random Forest models locally on Android via ONNX Runtime without requiring cloud uploads.
3.  **Dual-Dataset Feature Matching:** Evaluates APK permissions against both MH100K ($166$ features) and TUANDROMD ($214$ permission names) schemas.
4.  **DEX Bytecode API Scanner:** Detects static references to $27$ high-interest system and runtime APIs across `classes.dex` files.
5.  **Built-in Model Self-Test:** Includes a dedicated diagnostic button to validate ONNX model integrity against a known $241$-feature benchmark sample.
6.  **Privacy-First Architecture:** Performs all manifest parsing, DEX scanning, and ML inference offline on the user's device.

## Project Workflow

1.  **Data Collection & Preprocessing:** Load TUANDROMD and MH-100K datasets, filter uncertain/blank labels, remove duplicates, and verify binary ($0/1$) feature matrices.
2.  **Model Training & Validation:** Apply `GroupShuffleSplit` and train Random Forest classifiers using `scikit-learn`, evaluating accuracy, precision, and recall on held-out test splits.
3.  **ONNX Conversion:** Convert trained `.joblib` models to `.onnx` format via `skl2onnx` and verify $100\%$ label parity between Python and ONNX outputs.
4.  **Android App Integration:** Bundle `.onnx` models and JSON feature mappings into a Kotlin + Jetpack Compose Android project using ONNX Runtime Android.
5.  **Static Extraction & Inference:** Parse selected APK manifests and DEX headers on the phone, construct the $166$-feature input vector, and run local inference.
6.  **Result Visualization:** Display matched permissions, static API references, self-test status, and research classification results on the mobile UI.

## Future Scope

1.  Integration of dynamic behavioral analysis in an isolated sandbox environment.
2.  Expansion of the on-device MH-100K model to incorporate intent filters ($250$ features) and full API call graphs alongside permissions.
3.  Support for detecting obfuscated, packed, or dynamically loaded native code libraries.
4.  Automated SHA-256 hash lookup integration with threat intelligence feeds (e.g., VirusTotal API) as an optional online mode.
5.  Continuous retraining with modern Android API levels (Android 14/15+) and recent malware families.

## Conclusion

The **AI Mobile Security Threat Analyzer** demonstrates how static Android program analysis and lightweight edge machine learning can be combined to inspect APK permission footprints directly on a mobile device. By bridging Python-based Random Forest modeling with ONNX Runtime on Android, the project provides an accessible, privacy-preserving educational tool for understanding mobile application permissions, static API references, and the practical boundaries of ML-based security research.