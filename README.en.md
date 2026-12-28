# SauceDemo Autotests

[![UI tests](https://github.com/A160LKN/saucedemo-autotests/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/A160LKN/saucedemo-autotests/actions/workflows/tests.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

One UI test suite for the [saucedemo.com](https://www.saucedemo.com/) demo shop in two languages: [Python](python) and [Java](java).

## About

- **Purpose:** A training UI test suite for a demo shop, in Python and Java.
- **Problem it solves:** Show the same tests in two languages to compare the approaches.
- **Who it is for:** Engineers starting out in test automation.
- **Status:** Training project, complete.

## What is tested

**Login**
- successful login with valid credentials;
- negative scenarios (parameterised test): wrong password, locked-out user, empty username, empty password.

**Cart**
- adding a product to the cart;
- removing a product from the cart.

## Two approaches side by side

| | Python | Java |
|---|---|---|
| Version | Python 3.10+ | Java 17, Maven |
| Tests | pytest | JUnit 5 |
| Browser | Selenium WebDriver 4 | Selenium WebDriver 4 |
| Opening and closing the browser | fixture in [`conftest.py`](python/conftest.py) | [`BaseTest`](java/src/test/java/tests/BaseTest.java) base class |
| Parameters | `@pytest.mark.parametrize` | `@ParameterizedTest` + `@CsvSource` |
| Allure report | `@allure.step`, `epic`, `feature`, `severity` | `@Step`, `@Epic`, `@Feature`, `@Severity` |
| Test data | [`utils/data.py`](python/utils/data.py) | [`TestData`](java/src/test/java/utils/TestData.java) |

Both suites use the **Page Object** pattern with a `BasePage` base class, **explicit waits** (`WebDriverWait`) instead of sleeps, and attach a **screenshot on failure** to the report.

## Structure

```
├── python
│   ├── pages          — Page Objects: site pages and actions on them
│   ├── tests          — tests
│   ├── utils          — test data
│   └── conftest.py    — browser fixture and screenshot on failure
└── java
    └── src/test/java
        ├── pages      — Page Objects: site pages and actions on them
        ├── tests      — tests and the BaseTest base class
        └── utils      — test data and the screenshot extension
```

## Running

Google Chrome is required. Selenium downloads the matching browser driver itself. `HEADLESS=1` runs the tests without a browser window, which is how they run in CI (GitHub Actions, on every push and daily).

**Python** (3.10+, [Allure](https://allurereport.org/) for the report):

```bash
cd python
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest
allure serve allure-results
```

**Java** (JDK 17+, Maven):

```bash
cd java
mvn clean test
mvn allure:serve
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
