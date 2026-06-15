# Postman API Tests

Postman/Newman API automation for the public Automation in Testing service.

This module contains focused Postman collections for authentication, booking
flows, and public-site API coverage, with Gradle tasks that run them through a
pinned Newman dependency.

## Stack

- Postman collections
- Newman
- npm
- Gradle

## Coverage Areas

- Authentication
- Booking create, read, update, partial update, and delete requests
- Room discovery, branding, messages, and health checks
- Environment-specific execution against production or local targets

## Files

- `collections/authentication-api-tests.postman_collection.json`
- `collections/booking-api-tests.postman_collection.json`
- `collections/public-api-tests.postman_collection.json`
- `environments/production.postman_environment.json`
- `environments/local.postman_environment.json`
- `build.gradle`

## Run

From the repository root:

```bash
./gradlew :postman-api-tests:postmanTest
./gradlew :postman-api-tests:postmanLocalTest
```

Run a single collection:

```bash
./gradlew :postman-api-tests:postmanAuthenticationTest
./gradlew :postman-api-tests:postmanBookingTest
./gradlew :postman-api-tests:postmanPublicApiTest
```

Run a single collection against the local environment:

```bash
./gradlew :postman-api-tests:postmanAuthenticationLocalTest
./gradlew :postman-api-tests:postmanBookingLocalTest
./gradlew :postman-api-tests:postmanPublicApiLocalTest
```

Select the environment by Gradle property:

```bash
./gradlew :postman-api-tests:postmanTest -PpostmanEnvironment=production
./gradlew :postman-api-tests:postmanTest -PpostmanEnvironment=local
```

## Reports

JSON reports are written under:

```text
postman-api-tests/build/reports/postman/
```

The aggregated `postmanTest` task produces one report per collection.

## Notes

- The Gradle tasks run `npm exec -- newman ...` and install the pinned Newman
  dependency with `npm ci` when needed.
- This module is included in the root `apiTest`, `portfolioTest`, and `check`
  flows.
