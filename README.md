name: Build VYBE APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: android-actions/setup-android@v3

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Extract project
        run: unzip -o VYBE_Android_Corregido.zip

      - name: Build APK
        working-directory: VYBE_Android
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: VYBE-debug-APK
          path: VYBE_Android/app/build/outputs/apk/debug/app-debug.apk
