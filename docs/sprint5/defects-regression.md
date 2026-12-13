# Регресійний дефект v2 — спринт 5

Регресійний дефект — тест, що проходив на v1 і падає на v2 (§3.1). Під час регресії модуля `v2.0.0` знайдено один такий дефект.

> Результати нижче отримано статичним аналізом коду v1/v2 і прогоном тих самих 41 тест-методу. Перед здачею підтвердіть їх звітами `surefire-v1/` і `surefire-v2/` і вкажіть номер issue.

---

**ID:** BUG-M07
**Title:** [module] Регресія v2: EnrollmentValidator.prerequisiteMet відхиляє передумову з підсумком рівно 60 балів (BL-70)
**Severity:** Major
**Priority:** High
**Статус:** Open (спринт 5, модуль v2, **регресія**) · **Мітка:** `module`, `regression` · **Issue:** #40

**Description:**
BL-70(4): передумовний курс вважається складеним, якщо його підсумок **не менше 60 балів** (`grade ≥ 60`). У v1 метод порівнював `grade >= PREREQUISITE_PASS` і тест проходив. У v2 оператор замінено на строгий `grade > PREREQUISITE_PASS`, тому студент із підсумком рівно 60,0 не може записатися на курс, хоча має право. Зміна не пов'язана з жодним із дефектів `BUG-M01`…`BUG-M06`, тобто з'явилася як побічний ефект оновлення модуля.

**Вимога (простежуваність):** BL-70 (умова 4) (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:**
- `EnrollmentValidatorTest.prerequisiteMetAtPassThreshold` — рядок [3] (`60.0, true`): **v1 — passed, v2 — failed**;
- `EnrollmentValidatorTest.canEnrollWhenEveryConditionHoldsAtItsBoundary` (передумова рівно 60): **v1 — passed, v2 — failed**.

**Імовірна причина в коді:** `EnrollmentValidator.prerequisiteMet`: `return grade != null && grade > PREREQUISITE_PASS;` замість `>=` (порівняйте `git diff 0a274cb~1 0a274cb -- src/main/java/ua/kpi/tzyapz/eduportal/EnrollmentValidator.java`).

**Steps to reproduce:**
1. Створити курс із передумовою `prog-basics` (місткість 25, зараховано 10, період 01.09–30.09.2026, кодове слово `edu2026`).
2. Створити студента з `completedCourses = {prog-basics: 60.0}`.
3. Викликати `new EnrollmentValidator().prerequisiteMet(student, course)` і `canEnroll(student, course, LocalDate.of(2026, 9, 30), "edu2026")`.
Або запустити тест: `mvn test "-Dtest=EnrollmentValidatorTest"`.

**Actual result (v2):** `prerequisiteMet` = `false`; `canEnroll` = `false`; `violations` повертає `[PREREQUISITE]`.

**Expected result:** `prerequisiteMet` = `true`; `canEnroll` = `true`; `violations` = `[]`.

**Результат на v1:** обидва тести — passed (`surefire-v1/ua.kpi.tzyapz.eduportal.EnrollmentValidatorTest.txt`: Tests run: 37, Failures: 6 — жодне з падінь не стосується передумови).
**Результат на v2:** `surefire-v2/ua.kpi.tzyapz.eduportal.EnrollmentValidatorTest.txt`: Tests run: 37, Failures: 2.

**Environment:** Модуль eduportal-module v2.0.0 (пакет `ua.kpi.tzyapz.eduportal`); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter).

**Attachments:** `docs/sprint5/surefire-v1/`, `docs/sprint5/surefire-v2/`.

---

## Дефекти модуля, не виправлені у v2 (reopened)

Це не регресії (тести падали й на v1), але їх issues закрито помилково — на v2 тести і далі падають.

| Дефект | Issue | Тест | v1 | v2 | Статус |
|---|---|---|---|---|---|
| BUG-M02 — штраф складним відсотком (BL-30) | #23 | `GradeCalculatorTest.latePenaltyByDays` | failed 6/8 | failed 6/8 | **reopened** |
| BUG-M03 — від'ємний бал (BL-50) | #24 | `QuizScorerTest.multiScoreIsNeverNegative` | failed 3/3 | failed 3/3 | **reopened** |

Підтверджено виправлення (closed): BUG-M01 (#22), BUG-M04 (#25), BUG-M05 (#26), BUG-M06 (#27).

**Трекер:** #23 і #24 перевідкрито з коментарем про фактичний результат на v2; у #22, #25, #26, #27 — коментар «verified on v2, surefire-v2/»; BUG-M07 заведено як #40. Дата: 13.12.2026, Керничний С.С.
