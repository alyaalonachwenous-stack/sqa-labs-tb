<<<<<<< HEAD
<<<<<<< HEAD
**ID:** BUG-M05
**Title:** [module] EnrollmentValidator.withinPeriod не перевіряє кінець періоду зарахування — зарахування можливе після закриття (BL-70)
=======
**ID:** BUG-M06
**Title:** [module] EnrollmentValidator.hasCapacity дозволяє зарахування на заповнений курс (enrolled = capacity) (BL-70)
>>>>>>> main
=======
**ID:** BUG-M06
**Title:** [module] EnrollmentValidator.hasCapacity дозволяє зарахування на заповнений курс (enrolled = capacity) (BL-70)
=======
<<<<<<< HEAD
**ID:** BUG-M05
**Title:** [module] EnrollmentValidator.withinPeriod не перевіряє кінець періоду зарахування — зарахування можливе після закриття (BL-70)
=======
**ID:** BUG-M06
**Title:** [module] EnrollmentValidator.hasCapacity дозволяє зарахування на заповнений курс (enrolled = capacity) (BL-70)
>>>>>>> main
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862
>>>>>>> main
**Severity:** Major
**Priority:** High
**Статус:** Open (спринт 4, модуль v1) · **Мітка:** `module`

**Description:**
<<<<<<< HEAD
<<<<<<< HEAD
BL-70(2): `today` має бути у межах періоду зарахування **включно з датами початку і кінця**. Метод перевіряє лише, що дата не раніша за `enrolStart`, а верхню межу `enrolEnd` ігнорує. У результаті студент може зарахуватися на курс після завершення періоду, а `violations(...)` не повертає код `PERIOD`.

**Вимога (простежуваність):** BL-70 (умова 2), F-40 (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `EnrollmentValidatorTest.withinPeriodAtEndBoundary` — рядки [3] (2026-10-01) і [4] (2027-01-01); `EnrollmentValidatorTest.cannotEnrollAfterPeriodEnd`. Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `EnrollmentValidator.withinPeriod` лише `!today.isBefore(course.enrolStart())`, немає `&& !today.isAfter(course.enrolEnd())`.

**Steps to reproduce:**
1. Створити курс `new Course("tzyapz", "edu2026", LocalDate.of(2026,9,1), LocalDate.of(2026,9,30), 25, 10, null)`.
2. Викликати `new EnrollmentValidator().withinPeriod(course, LocalDate.of(2026,10,1))`.
3. Викликати `canEnroll(student, course, LocalDate.of(2026,10,1), "edu2026")` для студента без вимог до передумови.
Або запустити тест: `mvn test -Dtest=EnrollmentValidatorTest`.

**Actual result:** `withinPeriod(course, 2026-10-01)` = `true`; `withinPeriod(course, 2027-01-01)` = `true`; `canEnroll(...)` = `true`.

=======
BL-70(3): вільні місця є, якщо кількість зарахованих **менша** за місткість (`enrolled < capacity`). Метод порівнює `enrolled <= capacity`, тому коли курс уже заповнений (зараховано рівно `capacity`), він усе ще повідомляє про вільні місця. Кожен курс може бути переповнений на одного студента; курс із нульовою місткістю приймає студентів.
=======
<<<<<<< HEAD
BL-70(2): `today` має бути у межах періоду зарахування **включно з датами початку і кінця**. Метод перевіряє лише, що дата не раніша за `enrolStart`, а верхню межу `enrolEnd` ігнорує. У результаті студент може зарахуватися на курс після завершення періоду, а `violations(...)` не повертає код `PERIOD`.
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862

**Вимога (простежуваність):** BL-70 (умова 3), F-40 (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `EnrollmentValidatorTest.hasCapacityAtBoundary` — рядки [3] (місткість 25, зараховано 25) і [5] (місткість 0, зараховано 0); `EnrollmentValidatorTest.cannotEnrollWhenCourseIsFull`. Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `EnrollmentValidator.hasCapacity` оператор `<=` замість `<`.

**Steps to reproduce:**
1. Створити курс із `capacity = 25` і `enrolled = 25` (період і передумова не обмежують).
2. Викликати `new EnrollmentValidator().hasCapacity(course)`.
3. Викликати `canEnroll(student, course, LocalDate.of(2026,9,8), "edu2026")` для студента, що виконує решту умов.
Або запустити тест: `mvn test -Dtest=EnrollmentValidatorTest`.

**Actual result:** `hasCapacity(capacity 25, enrolled 25)` = `true`; `hasCapacity(capacity 0, enrolled 0)` = `true`; `canEnroll(...)` = `true`.

<<<<<<< HEAD
**Expected result:** `hasCapacity` = `false` у обох випадках; `canEnroll` = `false` (порушення `CAPACITY`).
=======
>>>>>>> main
**Expected result:** `withinPeriod` = `false` для будь-якої дати після 2026-09-30; `canEnroll` = `false` (порушення `PERIOD`).
=======
BL-70(3): вільні місця є, якщо кількість зарахованих **менша** за місткість (`enrolled < capacity`). Метод порівнює `enrolled <= capacity`, тому коли курс уже заповнений (зараховано рівно `capacity`), він усе ще повідомляє про вільні місця. Кожен курс може бути переповнений на одного студента; курс із нульовою місткістю приймає студентів.

**Вимога (простежуваність):** BL-70 (умова 3), F-40 (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `EnrollmentValidatorTest.hasCapacityAtBoundary` — рядки [3] (місткість 25, зараховано 25) і [5] (місткість 0, зараховано 0); `EnrollmentValidatorTest.cannotEnrollWhenCourseIsFull`. Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `EnrollmentValidator.hasCapacity` оператор `<=` замість `<`.

**Steps to reproduce:**
1. Створити курс із `capacity = 25` і `enrolled = 25` (період і передумова не обмежують).
2. Викликати `new EnrollmentValidator().hasCapacity(course)`.
3. Викликати `canEnroll(student, course, LocalDate.of(2026,9,8), "edu2026")` для студента, що виконує решту умов.
Або запустити тест: `mvn test -Dtest=EnrollmentValidatorTest`.

**Actual result:** `hasCapacity(capacity 25, enrolled 25)` = `true`; `hasCapacity(capacity 0, enrolled 0)` = `true`; `canEnroll(...)` = `true`.

**Expected result:** `hasCapacity` = `false` у обох випадках; `canEnroll` = `false` (порушення `CAPACITY`).
>>>>>>> main
<<<<<<< HEAD
=======
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862
>>>>>>> main

**Environment:** Модуль eduportal-module v1.0.0 (пакет ua.kpi.tzyapz.eduportal); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter); ОС: Windows 10/11. Команда запуску: `mvn test -Dtest=EnrollmentValidatorTest` (у PowerShell: `mvn test "-Dtest=EnrollmentValidatorTest"`)

**Attachments:** `target/surefire-reports/ua.kpi.tzyapz.eduportal.EnrollmentValidatorTest.txt`.
