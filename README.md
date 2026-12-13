# sqa-labs-tb

Репозиторій команди **Т3-QA («ЕдуПортал»)** для лабораторних робіт з дисципліни «Технології забезпечення якості програмних засобів» (2026).  
**Обраний продукт:** П6 «ЕдуПортал» (`eduportal` — система дистанційного навчання, SRS v1.1).

**Команда:** Матюшенко А.В. (`@annmat-cyber`), Керничний С.С. (`@Serhii1108`), Черноус А.Д. (`@alyaalonachwenous-stack`).

---

## Огляд Досьє якості (Спринти 1–5) та версій модуля

| Версія / Тег            | Спринт | Зміст та ключовий результат                                                                                                                                                         | Артефакти                                                          |
| :---------------------- | :----: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- |
| `v1` (документація)     | С1–С2  | Паспорт продукту, 2 BPMN-діаграми, 12 User Stories, аудит вимог (18 дефектів → `SRS-1.1.md`), план тестування                                                            | [`docs/sprint1/`](docs/sprint1/), [`docs/sprint2/`](docs/sprint2/) |
| `v1` (ручне тестування) |   С3   | 35 системних тест-кейсів (`TC-001`…`TC-035`) на Moodle Sandbox 5.3, виявлено 18 дефектів (`BUG-001`…`BUG-018`)                                                      | [`docs/sprint3/`](docs/sprint3/)                                   |
| `v1.0.0` (модуль)       |   С4   | Автотести JUnit 5 (41 метод / 122 запуски: `22 Failures` через `BUG-M01`…`BUG-M06`) та Selenium WebDriver (`5/5 passed`)                                            | [`docs/sprint4/`](docs/sprint4/)                                   |
| `v2.0.0` (модуль)       |   С5   | Регресія на модулі `v2.0.0`: 122 запуски, 11 failed (BUG-M02, BUG-M03 не виправлено; регресійний BUG-M07); покриття вимог 85,0 %; звіт про якість — рішення No-Go | [`docs/sprint5/`](docs/sprint5/)                                   |

### Ротація ролей команди за спринтами

| Учасник (ПІБ)      | GitHub                     |   С1    |   С2    |   С3    |   С4    |   С5    |
| :----------------- | :------------------------- | :-----: | :-----: | :-----: | :-----: | :-----: |
| **Матюшенко А.В.** | `@annmat-cyber`            | КТ + СМ |   ТА    |   ІТ    | КТ + СМ |   ТА    |
| **Керничний С.С.** | `@Serhii1108`              |   ТА    |   ІТ    | КТ + СМ |   ТА    |   ІТ    |
| **Черноус А.Д.**   | `@alyaalonachwenous-stack` |   ІТ    | КТ + СМ |   ТА    |   ІТ    | КТ + СМ |

_(КТ — Керівник тестування; СМ — Скрам-майстер / рецензент; ТА — Тест-аналітик; ІТ — Інженер з тестування / SDET.)_

---

## Збірка і запуск тестів

Усі команди виконуються з кореня репозиторію (там, де `pom.xml`). **У PowerShell параметри `-D…` беріть у лапки.**

| Мета                                           | Команда                                                                |
| :--------------------------------------------- | :--------------------------------------------------------------------- |
| Усі юніт-тести (UI за замовчуванням виключено) | `mvn clean test`                                                       |
| Один тест-клас                                 | `mvn test "-Dtest=GradeCalculatorTest"`                                |
| Лише UI-тести (headless Chrome + інтернет)     | `mvn test "-Dgroups=ui" "-DexcludedGroups=none"`                       |
| UI-тести з видимим вікном браузера             | `mvn test "-Dgroups=ui" "-DexcludedGroups=none" "-Dui.headless=false"` |
| Усі тести разом (юніт + UI)                    | `mvn test "-DexcludedGroups=none"`                                     |

**Результат на модулі `v2.0.0` (Спринт 5):** юніт-набір — `Tests run: 122, Failures: 11` (`BUILD FAILURE`): 4 дефекти модуля виправлено (BUG-M01, M04, M05, M06), BUG-M02 і BUG-M03 — reopened, BUG-M07 — новий регресійний дефект. Звіти: [`docs/sprint5/surefire-v1/`](docs/sprint5/surefire-v1/), [`docs/sprint5/surefire-v2/`](docs/sprint5/surefire-v2/).

---

## Трекер дефектів

- Дефекти модуля: [GitHub Issues](https://github.com/alyaalonachwenous-stack/sqa-labs-tb/issues?q=label%3Amodule) (мітка `module`, #22–#27 і регресійний BUG-M07 — #43).
- Дефекти demo: реєстр [`docs/sprint3/bug-reports.md`](docs/sprint3/bug-reports.md) (BUG-001…BUG-018).

---

## Структура репозиторію

```text
.
├── README.md                                    ← цей файл (огляд Досьє якості v1–v5 та v2.0.0)
├── pom.xml                                      ← JDK 17, JUnit 5.10.2, Selenium 4.21.0, Surefire 3.2.5 (модуль v2.0.0)
├── .gitignore
├── selenium-ide/
│   ├── eduportal.side                           ← проєкт Selenium IDE (2 сценарії: вхід, пошук курсу)
│   └── export/                                  ← Java-чернетки експорту (довідково)
├── docs/
│   ├── team/charter.md                          ← статут команди та графік ротації ролей
│   ├── sprint1/                                 ← паспорт продукту, BPMN 2.0, беклог (US-01…US-12)
│   ├── sprint2/                                 ← SRS v1.1, реєстр 18 дефектів вимог, план тестування
│   ├── sprint3/                                 ← 35 тест-кейсів, журнали Run 1/2, 18 звітів про дефекти UI
│   ├── sprint4/                                 ← матриця покриття BL-10…BL-80, звіти BUG-M01…BUG-M06, Surefire v1
│   └── sprint5/                                 ← план регресії, журнал v2, звіти Surefire v1/v2, регресійний дефект, матриця, Звіт про якість
└── src/
    ├── main/java/ua/kpi/tzyapz/eduportal/       ← модуль бізнес-логіки v2.0.0 (GradeCalculator, QuizScorer, EnrollmentValidator + моделі)
    └── test/java/ua/kpi/tzyapz/eduportal/
        ├── GradeCalculatorTest.java             ← BL-10, BL-20, BL-30      (Матюшенко А.В.)
        ├── QuizScorerTest.java                  ← BL-40, BL-50, BL-60      (Керничний С.С.)
        ├── QuizQuestionTest.java                ← ключ питання             (Керничний С.С.)
        ├── EnrollmentValidatorTest.java         ← BL-70, BL-80             (Черноус А.Д.)
        └── ui/                                  ← WebDriver-тести, @Tag("ui") (Черноус А.Д.)
            ├── UiTestBase.java                  ← браузер на кожен тест, headless за замовчуванням
            ├── LoginTest.java
            ├── CourseCatalogTest.java
            └── pages/ (LoginPage, CourseSearchPage)   ← Page Object
```
