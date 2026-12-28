# SauceDemo Autotests

[![UI tests](https://github.com/A160LKN/saucedemo-autotests/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/A160LKN/saucedemo-autotests/actions/workflows/tests.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[EN](README.en.md)

Один набор UI-автотестов для демо-магазина [saucedemo.com](https://www.saucedemo.com/) на двух языках: [Python](python) и [Java](java).

## О проекте

- **Назначение:** учебный набор UI-автотестов для демо-магазина на Python и Java.
- **Какую задачу решает:** показать одни и те же тесты на двух языках, чтобы сравнить подходы.
- **Для кого:** начинающие инженеры по автоматизации тестирования.
- **Статус:** учебный проект, завершён.

## Что проверяется

**Авторизация**
- успешный вход с верными данными;
- негативные сценарии (параметризованный тест): неверный пароль, заблокированный пользователь, пустой логин, пустой пароль.

**Корзина**
- добавление товара в корзину;
- удаление товара из корзины.

## Два подхода рядом

| | Python | Java |
|---|---|---|
| Версия | Python 3.10+ | Java 17, Maven |
| Тесты | pytest | JUnit 5 |
| Браузер | Selenium WebDriver 4 | Selenium WebDriver 4 |
| Запуск и закрытие браузера | фикстура в [`conftest.py`](python/conftest.py) | базовый класс [`BaseTest`](java/src/test/java/tests/BaseTest.java) |
| Параметризация | `@pytest.mark.parametrize` | `@ParameterizedTest` + `@CsvSource` |
| Отчёт Allure | `@allure.step`, `epic`, `feature`, `severity` | `@Step`, `@Epic`, `@Feature`, `@Severity` |
| Тестовые данные | [`utils/data.py`](python/utils/data.py) | [`TestData`](java/src/test/java/utils/TestData.java) |

В обоих наборах: паттерн **Page Object** с базовым классом `BasePage`, **явные ожидания** (`WebDriverWait`) вместо пауз и **скриншот при падении** в отчёте.

## Структура

```
├── python
│   ├── pages          — Page Object: страницы сайта и действия на них
│   ├── tests          — тесты
│   ├── utils          — тестовые данные
│   └── conftest.py    — фикстура браузера и скриншот при падении
└── java
    └── src/test/java
        ├── pages      — Page Object: страницы сайта и действия на них
        ├── tests      — тесты и базовый класс BaseTest
        └── utils      — тестовые данные и расширение для скриншотов
```

## Запуск

Нужен Google Chrome. Драйвер браузера нужной версии Selenium скачивает сам. Переменная `HEADLESS=1` запускает тесты без окна браузера: так они идут в CI (GitHub Actions, каждый push и раз в сутки).

**Python** (3.10+, для отчёта — [Allure](https://allurereport.org/)):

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

## Авторство и лицензия

© 2026 Айбол Казбаев. Исходный код открыт по лицензии MIT ([LICENSE](LICENSE)): его можно использовать, изменять и распространять при сохранении уведомления об авторских правах. Название проекта и его оформление лицензией не передаются.

Вопросы и предложения — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Об уязвимостях — по [политике безопасности](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
