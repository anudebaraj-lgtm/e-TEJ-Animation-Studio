name: Build TEJ APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Extract Android project
        run: |
          mkdir extracted
          ARCHIVE=$(find . -maxdepth 1 -name '*.zip' | head -n 1)
          unzip -q "$ARCHIVE" -d extracted

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - uses: android-actions/setup-android@v3

      - name: Install SDK
        run: sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Build APK
        working-directory: extracted/TEJ-Animation-Studio
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: TEJ-Animation-Studio-APK
          path: extracted/TEJ-Animation-Studio/app/build/outputs/apk/debug/app-debug.apk
