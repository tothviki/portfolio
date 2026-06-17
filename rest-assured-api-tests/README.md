# REST Assured API Tests

REST Assured API suite for the public Automation in Testing service.

This Java module demonstrates request and response validation, reusable API
clients, tracked cleanup of created bookings, and grouped TestNG execution for
smoke and regression coverage.

## Stack

- Java
- REST Assured
- TestNG
- Gradle

## Coverage Areas

- Authentication
- Booking creation
- Booking reads and filtered lookups
- Booking updates and unsupported-method checks
- Booking deletion and auth failures
- Public API checks for health, rooms, branding, and messages

## Layout

```text
rest-assured-api-tests/
|-- src/test/java/com/portfolio/base/
|-- src/test/java/com/portfolio/clients/
|-- src/test/java/com/portfolio/models/
|   |-- auth/
|   |-- booking/
|   |-- common/
|   `-- site/
|-- src/test/java/com/portfolio/payloads/
`-- src/test/java/com/portfolio/tests/
```

## Reviewer Path

Start with:

1. `src/test/java/com/portfolio/base/BookingApiTestBase.java`
2. `src/test/java/com/portfolio/clients/BookingClient.java`
3. `src/test/java/com/portfolio/payloads/AutomationInTestingTestData.java`
4. `src/test/java/com/portfolio/tests/booking/BookingCreationApiTests.java`
5. `src/test/java/com/portfolio/tests/booking/BookingReadApiTests.java`

## Run

From the repository root:

```bash
./gradlew :rest-assured-api-tests:test
./gradlew :rest-assured-api-tests:runSmokeTests
./gradlew :rest-assured-api-tests:runRegressionTests
```

## Reporting

- HTML report: `rest-assured-api-tests/build/reports/tests/test/index.html`
- XML results: `rest-assured-api-tests/build/test-results/test/`

## Environment

Set `AUTOMATION_IN_TESTING_BASE_URL` to target another deployment. The default
is `https://automationintesting.online`.

## Notes

- The shared base test acquires an auth token once and deletes tracked bookings
  after each test method.
- This module is included in the root `apiTest`, `javaTest`, `portfolioTest`,
  and `portfolioFullTest` tasks.
