<<<<<<< HEAD
<<<<<<< HEAD
**ID:** BUG-M02
**Title:** [module] GradeCalculator.latePenalty: штраф обчислюється складним відсотком (0,9^днів), а не −10 % за день (BL-30)
=======
**ID:** BUG-M03
**Title:** [module] QuizScorer.questionScore повертає від'ємний бал для питання з кількома правильними відповідями (BL-50)
>>>>>>> main
=======
**ID:** BUG-M03
**Title:** [module] QuizScorer.questionScore повертає від'ємний бал для питання з кількома правильними відповідями (BL-50)
=======
<<<<<<< HEAD
**ID:** BUG-M02
**Title:** [module] GradeCalculator.latePenalty: штраф обчислюється складним відсотком (0,9^днів), а не −10 % за день (BL-30)
=======
**ID:** BUG-M03
**Title:** [module] QuizScorer.questionScore повертає від'ємний бал для питання з кількома правильними відповідями (BL-50)
>>>>>>> main
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862
>>>>>>> main
**Severity:** Major
**Priority:** High
**Статус:** Open (спринт 4, модуль v1) · **Мітка:** `module`

**Description:**
<<<<<<< HEAD
<<<<<<< HEAD
BL-30 і F-60: штраф становить −10 % **від балу** за кожен повний день запізнення, але не більше −50 % загалом (тобто множник `1 − 0,1·min(днів, 5)`). У модулі бал множиться на `0,9` у степені кількості днів (складний відсоток), тож з 2-го дня штраф менший за вимогу, а максимальний штраф дорівнює −40,95 % замість −50 %. Для 0 і 1 дня результат збігається з вимогою, тому помилка непомітна на простих прикладах.

**Вимога (простежуваність):** BL-30 (F-60) (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `GradeCalculatorTest.latePenaltyByDays` — рядки [3]–[8] (запізнення 2, 3, 4, 5, 6 і 30 днів). Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `GradeCalculator.latePenalty` застосовано `score * Math.pow(0.9, cappedDays)` замість `score * (1 - 0.1 * cappedDays)`.

**Steps to reproduce:**
1. Створити `GradeCalculator calc = new GradeCalculator();`
2. Викликати `calc.latePenalty(80, 2)`, `calc.latePenalty(80, 3)`, `calc.latePenalty(80, 5)`, `calc.latePenalty(80, 30)`.
Або запустити тест: `mvn test -Dtest=GradeCalculatorTest`.

**Actual result:** `latePenalty(80, 2)` = 64.8; `(80, 3)` = 58.32; `(80, 4)` = 52.49; `(80, 5)` = 47.24; `(80, 6)` = 47.24; `(80, 30)` = 47.24.

**Expected result:** `latePenalty(80, 2)` = 64.00; `(80, 3)` = 56.00; `(80, 4)` = 48.00; `(80, 5)` = 40.00; `(80, 6)` = 40.00; `(80, 30)` = 40.00 (ліміт −50 %).

**Environment:** Модуль eduportal-module v1.0.0 (пакет ua.kpi.tzyapz.eduportal); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter); ОС: Windows 10/11. Команда запуску: `mvn test -Dtest=GradeCalculatorTest` (у PowerShell: `mvn test "-Dtest=GradeCalculatorTest"`)

=======
BL-50: бал за питання з кількома правильними = (обрані правильні / усі правильні) − (обрані неправильні / усі неправильні), **але не менше 0**. Метод повертає різницю часток без обмеження знизу, тому за переважно неправильних відповідей бал стає від'ємним і зменшує підсумок спроби (BL-60) нижче суми балів за інші питання.
=======
<<<<<<< HEAD
BL-30 і F-60: штраф становить −10 % **від балу** за кожен повний день запізнення, але не більше −50 % загалом (тобто множник `1 − 0,1·min(днів, 5)`). У модулі бал множиться на `0,9` у степені кількості днів (складний відсоток), тож з 2-го дня штраф менший за вимогу, а максимальний штраф дорівнює −40,95 % замість −50 %. Для 0 і 1 дня результат збігається з вимогою, тому помилка непомітна на простих прикладах.
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862

**Вимога (простежуваність):** BL-50 (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `QuizScorerTest.multiScoreIsNeverNegative` — рядки [1]–[3] (обрано c|d, c, a|c|d). Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `QuizScorer.questionScore` останній рядок `return correctShare - wrongShare;` без `Math.max(0.0, …)`.

**Steps to reproduce:**
1. Створити питання `new QuizQuestion("q2", Set.of("a","b","c","d"), Set.of("a","b"))` (правильні — a, b).
2. Викликати `new QuizScorer().questionScore(question, Set.of("c", "d"))`.
3. Повторити для наборів `Set.of("c")` та `Set.of("a", "c", "d")`.
Або запустити тест: `mvn test -Dtest=QuizScorerTest`.

**Actual result:** Обрано c, d → **−1.0**; обрано c → **−0.5**; обрано a, c, d → **−0.5**.

**Expected result:** У всіх трьох випадках бал **0.0** (бал не менше 0).

**Environment:** Модуль eduportal-module v1.0.0 (пакет ua.kpi.tzyapz.eduportal); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter); ОС: Windows 10/11. Команда запуску: `mvn test -Dtest=QuizScorerTest` (у PowerShell: `mvn test "-Dtest=QuizScorerTest"`)

<<<<<<< HEAD
**Attachments:** `target/surefire-reports/ua.kpi.tzyapz.eduportal.QuizScorerTest.txt`.
=======
>>>>>>> main
**Attachments:** `target/surefire-reports/ua.kpi.tzyapz.eduportal.GradeCalculatorTest.txt`.
=======
BL-50: бал за питання з кількома правильними = (обрані правильні / усі правильні) − (обрані неправильні / усі неправильні), **але не менше 0**. Метод повертає різницю часток без обмеження знизу, тому за переважно неправильних відповідей бал стає від'ємним і зменшує підсумок спроби (BL-60) нижче суми балів за інші питання.

**Вимога (простежуваність):** BL-50 (SRS v1.1, розділ 5)
**Тест, що фіксує дефект:** `QuizScorerTest.multiScoreIsNeverNegative` — рядки [1]–[3] (обрано c|d, c, a|c|d). Тест лишається «червоним» на v1; у спринті 5 він перевірить виправлення у v2 (closed / reopened).
**Імовірна причина в коді:** У `QuizScorer.questionScore` останній рядок `return correctShare - wrongShare;` без `Math.max(0.0, …)`.

**Steps to reproduce:**
1. Створити питання `new QuizQuestion("q2", Set.of("a","b","c","d"), Set.of("a","b"))` (правильні — a, b).
2. Викликати `new QuizScorer().questionScore(question, Set.of("c", "d"))`.
3. Повторити для наборів `Set.of("c")` та `Set.of("a", "c", "d")`.
Або запустити тест: `mvn test -Dtest=QuizScorerTest`.

**Actual result:** Обрано c, d → **−1.0**; обрано c → **−0.5**; обрано a, c, d → **−0.5**.

**Expected result:** У всіх трьох випадках бал **0.0** (бал не менше 0).

**Environment:** Модуль eduportal-module v1.0.0 (пакет ua.kpi.tzyapz.eduportal); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter); ОС: Windows 10/11. Команда запуску: `mvn test -Dtest=QuizScorerTest` (у PowerShell: `mvn test "-Dtest=QuizScorerTest"`)

**Attachments:** `target/surefire-reports/ua.kpi.tzyapz.eduportal.QuizScorerTest.txt`.
>>>>>>> main
<<<<<<< HEAD
=======
>>>>>>> b9f46d80686a6ec7000395cd10951159b8d5f862
>>>>>>> main
