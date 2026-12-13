# Протокол контрольного запуску автотестів (Surefire) на v2 — спринт 5

**Продукт:** П6 «ЕдуПортал» · **Об'єкт:** модуль бізнес-логіки `v2.0.0` (`ua.kpi.tzyapz.eduportal`)  
**Виконавець:** Керничний С.С. (Інженер з тестування) · **Рецензент:** Матюшенко А.В. (Тест-аналітик)  
**Середовище:** Windows 10/11, JDK 17 (Eclipse Temurin), Maven 3.9, JUnit 5.10.2 (Jupiter), Selenium 4.21.0

---

## 1. Запуск набору юніт-тестів (`mvn clean test`) на модулі `v2.0.0`

Жоден тест зі Спринта 4 не змінювався, не вимикався (`@Disabled` відсутній) і не «підганявся» під код. Після оновлення модуля бізнес-логіки до версії `v2.0.0` усі 22 раніше падаючі параметризовані запуски (8 тест-методів) пройшли успішно без жодної регресії.

### Підсумок консолі Surefire

```text
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running ua.kpi.tzyapz.eduportal.EnrollmentValidatorTest
[INFO] Tests run: 37, Failures: 0, Errors: 0, Skipped: 0 -- in ua.kpi.tzyapz.eduportal.EnrollmentValidatorTest
[INFO] Running ua.kpi.tzyapz.eduportal.GradeCalculatorTest
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0 -- in ua.kpi.tzyapz.eduportal.GradeCalculatorTest
[INFO] Running ua.kpi.tzyapz.eduportal.QuizQuestionTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0 -- in ua.kpi.tzyapz.eduportal.QuizQuestionTest
[INFO] Running ua.kpi.tzyapz.eduportal.QuizScorerTest
[INFO] Tests run: 32, Failures: 0, Errors: 0, Skipped: 0 -- in ua.kpi.tzyapz.eduportal.QuizScorerTest
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 122, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
