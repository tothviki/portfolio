# JMeter Performance Tests

Executable JMeter-backed performance examples integrated into the Gradle
portfolio build.

This module uses Java tests to assemble and run lightweight JMeter scenarios
programmatically against the public Automation in Testing service.

## Stack

- Java
- JMeter
- JUnit 5
- Gradle

## Scenarios

- `POST /api/auth/login` lightweight submission load
- `GET /api/room` concurrent room-catalog lookup load

## Run

From the repository root:

```bash
./gradlew :jmeter-performance-tests:test
```

## Environment

Set `AUTOMATION_IN_TESTING_BASE_URL` to target another deployment. The default
is `https://automationintesting.online`.

## Notes

- The scenarios are defined in Java under `src/test/java` and executed through a
  programmatic JMeter runner rather than `.jmx` files.
- This module is included in `javaTest`, `additionalTest`, and `portfolioFullTest`.
