# Журнал регресійного тестування (v2) — спринт 5

**Продукт:** П6 «ЕдуПортал» (`eduportal`) · **Команда:** Т3-QA («ЕдуПортал»)  
**Виконавець:** Керничний С.С. (Інженер з тестування) · **Рецензент:** Матюшенко А.В. (Тест-аналітик)  
**Об'єкти перевірки (v2):**

1. Модуль бізнес-логіки `ua.kpi.tzyapz.eduportal` версії **`v2.0.0`** (після виправлення дефектів `BUG-M01`…`BUG-M06`).
2. Демонстраційний вебзастосунок **Moodle Sandbox** (`https://sandbox.moodledemo.net`, версія Moodle 5.3).

Повна електронна таблиця з формулами та діаграмою: [`regression-log.xlsx`](regression-log.xlsx).  
Детальний протокол запуску Surefire для модуля `v2.0.0`: [`surefire-summary-v2.md`](surefire-summary-v2.md).

---

## 1. Зведений підсумок регресійного прогону (v1 → v2)

| Категорія перевірок                                             | Усього в наборі | `passed` на v1 | `failed` на v1 | `passed` на v2 | `failed` на v2 | Частка `passed` на v2 | Нових регресій |
| :-------------------------------------------------------------- | :-------------: | :------------: | :------------: | :------------: | :------------: | :-------------------: | :------------: |
| Ручні системні кейси (`TC-001`…`TC-035`, база — фінал Run 2 С3) |       35        |       20       |       15       |       20       |       15       |        57,1 %         |       0        |
| Юніт-тести JUnit 5 (методи)                                     |       41        |       33       |       8        |       41       |       0        |        100,0 %        |       0        |
| _— у т.ч. запусків Surefire (з параметрами)_                    |      _122_      |     _100_      |      _22_      |     _122_      |      _0_       |       _100,0 %_       |      _0_       |
| UI-автотести Selenium WebDriver (`@Tag("ui")`)                  |        5        |       5        |       0        |       5        |       0        |        100,0 %        |       0        |
| **Разом (унікальних перевірок у журналі)**                      |     **81**      |     **58**     |     **23**     |     **66**     |     **15**     |      **81,5 %**       |     **0**      |

**Підсумок верифікації дефектів:**

- **Виправлено (`closed`):** **6** унікальних дефектів модуля бізнес-логіки (`BUG-M01`…`BUG-M06`, GitHub Issues `#22`–`#27` у модулі `v2.0.0`; підтверджено переходом 8 тест-методів / 22 запусків Surefire зі стану `failed` у `passed`).
- **Повторно відкрито (`reopened`):** **14** основних звітів на публічному стенді `sandbox.moodledemo.net` (`BUG-001`…`BUG-014` за `docs/sprint3/bug-reports.md`; з урахуванням деталізації складених звітів `BUG-005`, `BUG-011`, `BUG-012` у Спринті 3 — 18 записів `BUG-001`…`BUG-018`), конфігурація стенда не змінювалась.
- **Нових регресійних дефектів (`new`):** **0**.

---

## 2. Верифікація виправлень у модулі бізнес-логіки `v2.0.0` (юніт-тести JUnit 5)

Під час запуску `mvn clean test` на модулі `v2.0.0` усі 41 тест-метод (122 запуски Surefire) завершилися зі статусом **`PASSED`** (`BUILD SUCCESS`).

| Клас.метод (`UT`)                                      |   Вимога    |  Результат v1   |   Результат v2   |     Зміна      |  Дефект (Issue)   | Статус дефекту |
| :----------------------------------------------------- | :---------: | :-------------: | :--------------: | :------------: | :---------------: | :------------: |
| `GradeCalculatorTest.ectsLetterAtBoundaries`           |    BL-20    | `failed` (1/13) | `passed` (13/13) | **виправлено** | `BUG-M01` (`#22`) |   **closed**   |
| `GradeCalculatorTest.latePenaltyByDays`                |    BL-30    | `failed` (6/8)  |  `passed` (8/8)  | **виправлено** | `BUG-M02` (`#23`) |   **closed**   |
| `QuizScorerTest.multiScoreIsNeverNegative`             |    BL-50    | `failed` (3/4)  |  `passed` (4/4)  | **виправлено** | `BUG-M03` (`#24`) |   **closed**   |
| `QuizScorerTest.attemptScoreIsRoundedToOneDecimal`     |    BL-60    | `failed` (6/8)  |  `passed` (8/8)  | **виправлено** | `BUG-M04` (`#25`) |   **closed**   |
| `EnrollmentValidatorTest.withinPeriodAtEndBoundary`    |  BL-70 (2)  | `failed` (2/4)  |  `passed` (4/4)  | **виправлено** | `BUG-M05` (`#26`) |   **closed**   |
| `EnrollmentValidatorTest.cannotEnrollAfterPeriodEnd`   |  BL-70 (2)  |    `failed`     |     `passed`     | **виправлено** | `BUG-M05` (`#26`) |   **closed**   |
| `EnrollmentValidatorTest.hasCapacityAtBoundary`        |  BL-70 (3)  | `failed` (2/5)  |  `passed` (5/5)  | **виправлено** | `BUG-M06` (`#27`) |   **closed**   |
| `EnrollmentValidatorTest.cannotEnrollWhenCourseIsFull` |  BL-70 (3)  |    `failed`     |     `passed`     | **виправлено** | `BUG-M06` (`#27`) |   **closed**   |
| Інші 33 тест-методи (100 запусків Surefire)            | BL-10…BL-80 |    `passed`     |     `passed`     |    без змін    |         —         |       —        |

---

## 3. Верифікація UI-автотестів Selenium WebDriver (`@Tag("ui")`)

| Клас.метод (`UI`)                                            | Кейс С3 |    Вимога    | Результат v1 | Результат v2 |  Зміна   | Дефект |
| :----------------------------------------------------------- | :-----: | :----------: | :----------: | :----------: | :------: | :----: |
| `LoginTest.validLoginOpensDashboard`                         | TC-001  | F-10, GUI-75 |   `passed`   |   `passed`   | без змін |   —    |
| `LoginTest.invalidPasswordShowsErrorAndKeepsUsername`        | TC-003  | F-10, GUI-20 |   `passed`   |   `passed`   | без змін |   —    |
| `CourseCatalogTest.homeListsCoursesWithTeacherWithoutLogin`  | TC-008  |     F-30     |   `passed`   |   `passed`   | без змін |   —    |
| `CourseCatalogTest.searchFindsCourseByNameFragment`          | TC-009  |    F-140     |   `passed`   |   `passed`   | без змін |   —    |
| `CourseCatalogTest.searchWithoutMatchesShowsNotFoundMessage` | TC-011  |     F-30     |   `passed`   |   `passed`   | без змін |   —    |

---

## 4. Журнал повторного прогону ручних кейсів (`TC-001`…`TC-035`) на demo Moodle 5.3

Усі 35 тест-кейсів Спринта 3 (в актуальній редакції після рецензії та `Run 2` від 11.11.2026) повторно виконано на стенді `https://sandbox.moodledemo.net` із попереднім розгортанням тестових даних `PREP-1`…`PREP-6`.

|  TC-ID   |       Вимога       | Результат на v1 (фінал С3) | Результат на v2 (С5) |  Зміна   |        Дефект        | Статус дефекту після верифікації |
| :------: | :----------------: | :------------------------: | :------------------: | :------: | :------------------: | :------------------------------: |
| `TC-001` |        F-10        |          `failed`          |       `failed`       | без змін |      `BUG-001`       |           **reopened**           |
| `TC-002` |        F-10        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-003` |       GUI-20       |          `failed`          |       `failed`       | без змін |      `BUG-002`       |           **reopened**           |
| `TC-004` |        F-10        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-005` |     F-10, S-20     |          `failed`          |       `failed`       | без змін |      `BUG-003`       |           **reopened**           |
| `TC-006` |       GUI-10       |          `failed`          |       `failed`       | без змін |      `BUG-007`       |           **reopened**           |
| `TC-007` |        F-20        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-008` |        F-30        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-009` |       F-140        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-010` |        F-30        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-011` |        F-30        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-012` |        F-40        |          `failed`          |       `failed`       | без змін |      `BUG-004`       |           **reopened**           |
| `TC-013` |        F-40        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-014` |       GUI-60       |          `failed`          |       `failed`       | без змін |      `BUG-006`       |           **reopened**           |
| `TC-015` |       GUI-50       |          `failed`          |       `failed`       | без змін |      `BUG-005`       |           **reopened**           |
| `TC-016` |        F-50        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-017` |        F-60        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-018` |       GUI-30       |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-019` |       GUI-30       |          `failed`          |       `failed`       | без змін | `BUG-009`, `BUG-010` |           **reopened**           |
| `TC-020` |    F-60, BL-30     |          `failed`          |       `failed`       | без змін |      `BUG-012`       |           **reopened**           |
| `TC-021` |    F-60, BL-30     |          `failed`          |       `failed`       | без змін |      `BUG-012`       |           **reopened**           |
| `TC-022` |        F-70        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-023` | F-80, BL-40, BL-60 |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-024` |       GUI-40       |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-025` |       GUI-45       |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-026` |    F-100, BL-20    |          `failed`          |       `failed`       | без змін |      `BUG-011`       |           **reopened**           |
| `TC-027` |    F-100, BL-20    |          `failed`          |       `failed`       | без змін |      `BUG-011`       |           **reopened**           |
| `TC-028` |        F-90        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-029` |       GUI-80       |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-030` |       F-110        |          `failed`          |       `failed`       | без змін |      `BUG-013`       |           **reopened**           |
| `TC-031` |       F-120        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-032` |       GUI-70       |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-033` |       GUI-75       |          `failed`          |       `failed`       | без змін |      `BUG-008`       |           **reopened**           |
| `TC-034` |       F-130        |          `passed`          |       `passed`       | без змін |          —           |                —                 |
| `TC-035` |       GUI-90       |          `failed`          |       `failed`       | без змін |      `BUG-014`       |           **reopened**           |

**Позначка рецензента:** Матюшенко А.В. (Тест-аналітик) — перевірено, розбіжностей із `regression-log.xlsx` та фінальними підсумками Run 2 Спринта 3 немає.
