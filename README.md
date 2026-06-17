# QA Automation Portfolio - Viktória Tóth

[![CI](https://github.com/tothviki/qa-portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/tothviki/qa-portfolio/actions/workflows/ci.yml)
![Playwright](https://img.shields.io/badge/Framework-Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Python](https://img.shields.io/badge/Language-Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-007396?style=flat&logo=openjdk&logoColor=white)

Senior QA Automation / SDET portfolio covering API, web, mobile, and performance
testing with Playwright, pytest, REST Assured, Postman/Newman, Selenium, Appium,
and JMeter.

The repository is organized as a multi-module portfolio. Playwright is the
largest end-to-end example, with additional implementations in Python, Java, and
Postman to show the same system from different automation angles.

## Modules

| Area | Module | Focus |
| --- | --- | --- |
| Main example | [playwright-tests](playwright-tests) | TypeScript Playwright API, UI, and E2E coverage |
| API automation | [python-api-tests](python-api-tests) | Python + pytest API tests, contract checks, and unit tests |
| API automation | [rest-assured-api-tests](rest-assured-api-tests) | Java + REST Assured API regression suite |
| API automation | [postman-api-tests](postman-api-tests) | Newman-driven Postman collections |
| Web UI example | [selenium-web-tests](selenium-web-tests) | Java + Selenium browser checks |
| Mobile web example | [appium-mobile-tests](appium-mobile-tests) | Android Chrome mobile-web checks |
| Performance example | [jmeter-performance-tests](jmeter-performance-tests) | Lightweight JMeter-backed load scenarios |

## What The Portfolio Demonstrates

- API coverage through Playwright API, pytest, REST Assured, and Postman/Newman
- Browser automation through Playwright and Selenium
- Mobile web automation through Appium
- Lightweight performance validation through JMeter
- Reusable fixtures, clients, page objects, cleanup patterns, and test data
- Repository-level Gradle tasks for repeatable local and CI execution

## Tech Stack

- Languages: TypeScript, Python, Java
- Test frameworks: Playwright Test, pytest, REST Assured, TestNG, JUnit 5, Newman
- UI automation: Playwright, Selenium WebDriver, Appium
- Performance: JMeter
- Tooling: Gradle, npm, GitHub Actions, Ruff, MyPy, ESLint, Prettier

## Repository Structure

```text
qa-portfolio/
|-- appium-mobile-tests/
|-- jmeter-performance-tests/
|-- playwright-tests/
|-- postman-api-tests/
|-- python-api-tests/
|-- rest-assured-api-tests/
|-- selenium-web-tests/
|-- build.gradle
|-- settings.gradle
`-- README.md
```

## Running From The Root

Run commands from the repository root unless a module `README` says otherwise.

### Recommended portfolio validation

Runs the main browser and API showcase used by the root `portfolioTest` task:

```bash
./gradlew portfolioTest
```

This currently includes:

- `:rest-assured-api-tests:test`
- `:playwright-tests:playwrightTypeCheck`
- `:playwright-tests:playwrightTest`
- `:postman-api-tests:postmanTest`

### API-focused run

Runs the API-oriented suites across Playwright API, Python, REST Assured, and
Postman:

```bash
./gradlew apiTest
```

### Python-only run

```bash
./gradlew pythonTest
./gradlew pythonQuality
```

### Java-based modules

Runs REST Assured, Selenium, Appium, and JMeter:

```bash
./gradlew javaTest
```

### Additional sample modules

Runs Selenium, Appium, and JMeter:

```bash
./gradlew additionalTest
```

### Full portfolio run

Runs `portfolioTest` plus the additional sample modules:

```bash
./gradlew portfolioFullTest
```

### Standard Gradle lifecycle

```bash
./gradlew clean build
```

`check` includes:

- `:playwright-tests:playwrightTypeCheck`
- `:playwright-tests:playwrightTest`
- `:postman-api-tests:postmanTest`
- `pythonTest`

## Common Module Commands

```bash
./gradlew :playwright-tests:playwrightApiTest
./gradlew :playwright-tests:playwrightUiTest
./gradlew :playwright-tests:playwrightSmokeTest
./gradlew :playwright-tests:playwrightTypeCheck
./gradlew pythonTest
./gradlew pythonQuality
./gradlew :rest-assured-api-tests:test
./gradlew :rest-assured-api-tests:runSmokeTests
./gradlew :rest-assured-api-tests:runRegressionTests
./gradlew :postman-api-tests:postmanTest
./gradlew :postman-api-tests:postmanLocalTest
./gradlew :selenium-web-tests:test
./gradlew :appium-mobile-tests:test
./gradlew :jmeter-performance-tests:test
```

## Environment Notes

- Most modules default to `https://automationintesting.online`.
- Playwright browser suites require installed Playwright browser binaries.
- Selenium requires a local Chrome/Chromedriver-compatible environment.
- Appium tests are opt-in and skip unless `RUN_APPIUM_TESTS=true`.
- Python is a standalone folder used by custom root tasks, not a Gradle subproject in `settings.gradle`.

See each module `README` for setup details, reports, and review paths.
