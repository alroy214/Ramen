# Ramen

A native Android hackathon prototype exploring a shared restaurant workflow, from camera-based entry to menu discovery and participant and billing interfaces.

![Java](https://img.shields.io/badge/Java-Android-3DDC84) ![Status](https://img.shields.io/badge/Status-Hackathon%20prototype-64748b)

## Engineering approach

- **Scanner integration:** Code Scanner / ZXing decode callbacks, camera preview lifecycle management and navigation into the main activity.
- **Menu interaction:** text-driven filtering, category selection and adapter-backed list rendering.
- **UI structure:** AndroidX fragments, view binding and dedicated menu, participant and billing interfaces. The prototype does not establish production order or payment processing.

## Tech stack

Java · AndroidX · Material Components · Volley · Glide · Code Scanner / ZXing

## Getting started

```bash
git clone https://github.com/alroy214/Ramen.git
```

Open the project in Android Studio, sync Gradle, and run the `app` configuration. Camera access is needed for scanning.

The original project targets Android API 30 (minimum API 19). Historical dependencies and backend services may need updates; the original service availability has not been verified.

## Project status

A 2021 hackathon prototype, retained as a portfolio project. This is not a production ordering or payment application.
