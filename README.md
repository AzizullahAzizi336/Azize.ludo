# زما موسم | My Weather

A simple Pashto-first Android weather app powered by the free Open-Meteo API.

## Features
- Search weather by city name.
- Current temperature, feels-like temperature, humidity, wind and rainfall.
- Seven-day forecast.
- Optional current-location weather (location permission is requested only when you tap **زما ځای**).
- Right-to-left Pashto interface.
- No API key required.

## Build an APK
The GitHub Actions workflow builds a debug APK automatically whenever code is pushed to `main`.

1. Open the **Actions** tab in this repository.
2. Select **Build Android APK** and wait for the workflow to finish.
3. Open the completed run and download the **My-Weather-debug-apk** artifact.
4. Extract the ZIP and install `app-debug.apk` on your Android phone. You may need to allow installation from your browser/file manager.

## Local build
Requires JDK 17, Android SDK (platform 35), and Gradle 8.9.

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`

Weather data: [Open-Meteo](https://open-meteo.com/). Forecast accuracy and availability depend on the provider.
