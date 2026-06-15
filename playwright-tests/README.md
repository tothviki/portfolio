# Playwright Tests

Playwright + TypeScript portfolio tests for the public Automation in Testing /
Shady Meadows B&B demo site.

The suite targets `https://automationintesting.online` by default. Set
`AUTOMATION_IN_TESTING_BASE_URL` to point at another deployment.

## Stack

- TypeScript
- Playwright Test
- Zod schema validation
- ESLint
- Prettier
- npm
- Gradle wrapper tasks for root-level execution

## Coverage

| Layer | Location | Playwright projects | Focus |
| --- | --- | --- | --- |
| API | `src/api` | `api` | Auth, rooms, booking CRUD, consistency, health, and site content |
| UI | `src/ui` | `ui-chrome`, `ui-firefox`, `ui-webkit` | Availability search, room details, reservation entry, contact validation, compatibility |
| E2E | `src/e2e` | `e2e`, `e2e-firefox`, `e2e-webkit` | Booking availability, reservation journeys, cancellation, and message propagation |

## Project Layout

```text
playwright-tests/
|-- src/api/
|-- src/e2e/
|-- src/fixtures/
|-- src/models/
|-- src/pages/
|-- src/schemas/
|-- src/ui/
|-- src/utils/
|-- playwright.config.ts
|-- package.json
`-- build.gradle
```

## Reviewer Path

Start with:

1. `src/fixtures/automationInTesting.fixture.ts`
2. `src/utils/automationInTestingClient.ts`
3. `src/pages/BookingPage.ts`
4. `src/pages/ContactPage.ts`
5. `src/api/bookingCreate.spec.ts`
6. `src/api/bookingEdgeCases.spec.ts`
7. `src/e2e/bookingFlow.spec.ts`
8. `playwright.config.ts`

## Test Design

- Each spec is tagged with one primary layer tag: `@api`, `@ui`, or `@e2e`.
- Purpose tags such as `@smoke`, `@regression`, `@contract`, and
  `@cross-browser` are additive.
- API-created bookings are tracked with the shared fixture and deleted during
  teardown where possible.
- UI tests stay read-only around shared public data and avoid completing
  persistent public bookings.

## Setup

From `playwright-tests/`:

```bash
npm install
npx playwright install
```

## Run With npm

Run commands from `playwright-tests/`.

```bash
npm test
npm run test:api
npm run test:web
npm run test:smoke
npm run test:e2e
npm run test:e2e:all
npm run test:ui:chrome
npm run test:ui:firefox
npm run test:ui:webkit
npm run test:ui:cross-browser
npm run test:debug
npm run test:ui
npm run lint
npm run format:check
npm run typecheck
npm run report
```

Examples:

```bash
npx playwright test src/e2e/bookingFlow.spec.ts --project=e2e
npx playwright test --grep @cross-browser
npx playwright test --project=ui-firefox src/ui/crossBrowser.spec.ts
```

## Run With Gradle

Run commands from the repository root.

```bash
./gradlew :playwright-tests:npmInstall
./gradlew :playwright-tests:playwrightTest
./gradlew :playwright-tests:playwrightApiTest
./gradlew :playwright-tests:playwrightUiTest
./gradlew :playwright-tests:playwrightWebTest
./gradlew :playwright-tests:playwrightSmokeTest
./gradlew :playwright-tests:playwrightTypeCheck
./gradlew :playwright-tests:playwrightLint
./gradlew :playwright-tests:playwrightReport
```

Repository-level tasks that include this module:

```bash
./gradlew apiTest
./gradlew portfolioTest
./gradlew clean build
```

## Reports And Artifacts

- HTML report: `test-reports/html`
- JSON results: `test-reports/results.json`
- Failure traces, screenshots, and videos: `test-results/<project>`

## Notes

- Install Playwright browser binaries before running browser projects locally or in CI.
- The root `portfolioTest` task runs `playwrightTypeCheck` plus the active
  `playwrightTest` suite.
- `playwrightUiTest` and `playwrightWebTest` both delegate to `npm run test:web`
  in the current Gradle wiring.
