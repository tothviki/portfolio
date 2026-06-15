# Appium Mobile Tests

Appium-based mobile web automation examples for the public Automation in Testing
site running in Android Chrome.

This module is intentionally opt-in because it depends on a live Appium server
and an emulator or physical Android device.

## Stack

- Java
- Appium Java Client
- JUnit 5
- Gradle

## Coverage Areas

- Open the booking section and verify mobile room content
- Search for available dates and open a reservation page
- Submit an invalid contact form and verify validation feedback

## Run

From the repository root:

```bash
./gradlew :appium-mobile-tests:test
```

Required environment for real execution:

```bash
RUN_APPIUM_TESTS=true
APPIUM_SERVER_URL=http://127.0.0.1:4723
MOBILE_BASE_URL=https://automationintesting.online
ANDROID_DEVICE_NAME=Android
ANDROID_UDID=<optional-device-udid>
```

## Behavior

- Tests are skipped unless `RUN_APPIUM_TESTS=true`.
- The suite opens the public website in a real mobile Chrome session; no custom
  APK is required.
- The base test uses Appium `UiAutomator2` with `browserName=Chrome`.

## Notes

- This module is included in `javaTest`, `additionalTest`, and `portfolioFullTest`.
