# Python API Tests

Python + pytest API automation for the public Automation in Testing / Shady
Meadows B&B demo service.

This module covers authentication, booking CRUD behavior, validation and
negative paths, response-contract checks, and unit tests around the Python
client and generated data.

## Stack

- Python 3.11+
- pytest
- requests
- jsonschema
- Ruff
- MyPy

## Layout

```text
python-api-tests/
|-- python_api_tests/
|   |-- clients/
|   |-- config/
|   |-- models/
|   `-- utils/
|-- schemas/
|-- tests/
|-- pyproject.toml
|-- pytest.ini
|-- requirements.txt
|-- requirements-dev.txt
`-- README.md
```

## Coverage Areas

- Auth token creation and invalid-credential handling
- Booking create, read, update, and delete flows
- Validation errors for malformed or incomplete payloads
- Negative cases such as missing auth, unsupported methods, and malformed JSON
- JSON-schema checks for auth, booking, validation, and public endpoints
- Unit tests for request construction, auth caching, cleanup behavior, and test data

## Setup

Preferred from the repository root:

```bash
./gradlew pythonTest
./gradlew pythonQuality
```

Those custom root tasks create and refresh `python-api-tests/.venv`
automatically.

If you want to run `pytest` directly from this directory:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

## Run

From the repository root:

```bash
./gradlew pythonTest
./gradlew pythonQuality
```

From `python-api-tests/`:

```bash
pytest
pytest -m smoke
pytest -m crud
pytest -m negative
pytest -m validation
pytest -m contract
```

## Environment Variables

- `AUTOMATION_IN_TESTING_BASE_URL`: defaults to `https://automationintesting.online`
- `AUTOMATION_IN_TESTING_USERNAME`: defaults to `admin`
- `AUTOMATION_IN_TESTING_PASSWORD`: defaults to `password`
- `AUTOMATION_IN_TESTING_TIMEOUT_SECONDS`: defaults to `10`
- `TEST_RUN_ID`: overrides the generated run identifier
- `TEST_WORKER_INDEX`: helps isolate generated data across workers

## Reports

`./gradlew pythonTest` writes:

```text
python-api-tests/reports/junit.xml
```

## Notes

- The live integration tests run against a shared public demo service, so
  transient failures are still possible.
- Test data uses run-scoped identifiers and future dates to reduce collisions.
- Cleanup is tracked for API-created bookings where the service allows it.
