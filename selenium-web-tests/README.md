# Selenium Web Tests

Selenium WebDriver + Java browser tests for the public Automation in Testing /
Shady Meadows B&B demo site.

This module is a small JUnit 5 sample suite that exercises core user-visible web
flows through page objects.

## Stack

- Java
- Selenium WebDriver
- JUnit 5
- Gradle

## Coverage Areas

- Availability search
- Reservation entry from available rooms
- Reservation cancellation before guest submission
- Room details navigation
- Contact message submission

## Run

From the repository root:

```bash
./gradlew :selenium-web-tests:test
```

Environment options:

- `AUTOMATION_IN_TESTING_BASE_URL`: defaults to `https://automationintesting.online`
- `SELENIUM_HEADLESS`: defaults to `true`; set to `false` for a visible browser

## Notes

- The base test uses `ChromeDriver` directly with Chrome headless mode enabled by default.
- This module is included in `javaTest`, `additionalTest`, and `portfolioFullTest`.
