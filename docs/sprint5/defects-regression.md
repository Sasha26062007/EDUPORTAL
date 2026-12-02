# Реєстр та життєвий цикл дефектів у регресії — Спринт 5 (`#1–#17`)

- **Базова версія порівняння:** Спринт 3 (демо Moodle `BUG-001..BUG-010`, GitHub `#1–#10`) + Спринт 4 (`eduportal:1.0.0`, `MOD-BUG-001..006`, GitHub `#11–#16`).
- **Цільова версія v2:** `eduportal:2.0.0` + живий стенд `https://sandbox.moodledemo.net` (Sandbox 5.3, перевірка `2026-12-02`).

## 1. Зведена матриця статусів (`v1 → v2`)

| Джерело | Всього | Closed (verified) | Closed (not reproducible) | Open | Reopened | New / Open (Regression) |
|---|---:|---:|---:|---:|---:|---:|
| Демо Moodle (`#1–#10`) | 10 | 0 | **1** (`#3`) | **9** (`#1,#2,#4–#10`) | 0 | 0 |
| Модуль `eduportal` (`#11–#16`) | 6 | **4** (`#11,#14,#15,#16`) | 0 | 0 | **2** (`#12,#13`) | 0 |
| Нові регресії `v2` (`#17`) | 1 | 0 | 0 | 0 | 0 | **1** (`#17`) |
| **РАЗОМ** | **17** | **4** | **1** | **9** | **2** | **1** |

**Підсумок за статусами на 2026-12-02:** Закрито **5** дефектів (`29.4%` від загалу; серед власних багів модуля — **4 з 6 = 66.7%**), залишаються активними **12** дефектів (`9 Open` демо + `2 Reopened` + `1 Critical Regression`).

## 2. Повний статус дефектів `#1–#17`

| GitHub # | ID | Вимога | Severity | Priority | Статус v1 | Статус v2 | Доказ / Причина |
|---|---|---|---|---|---|---|---|
| **#1** | `BUG-001` | `GUI-20` | Minor | P3 | Open | **Open** | autofocus на #password відсутній на Sandbox 5.3 |
| **#2** | `BUG-002` | `S-20` | Major | P3 | Open | **Open** | lockoutthreshold = 0; акаунт не блокується після 3 помилок |
| **#3** | `BUG-003` | `F-20` | Major | P3 | Open | **Closed (not reproducible)** | protectusernames = 1 на Sandbox 5.3; нейтральне повідомлення |
| **#4** | `BUG-004` | `GUI-60` | Normal | P3 | Open | **Open** | Помилка кодового слова у верхньому банері замість під полем; поле не скидається |
| **#5** | `BUG-005` | `GUI-30` | Critical | P3 | Open | **Open** | Приймає .exe всупереч списку дозволених типів |
| **#6** | `BUG-006` | `GUI-30` | Normal | P3 | Open | **Open** | Дозволяє завантажити 6-й файл при ліміті 5 |
| **#7** | `BUG-007` | `BL-30` | Major | P2 | Open | **Open** | Штраф за запізнення не застосовується (100 замість 90; блокує TC-16) |
| **#8** | `BUG-008` | `F-80` | Major | P3 | Open | **Open** | Дозволена 4-та спроба тесту при ліміті 3 |
| **#9** | `BUG-009` | `F-90` | Major | P3 | Open | **Open** | Допис зі стоп-словом публікується без «Потребує перевірки» |
| **#10** | `BUG-010` | `GUI-45` | Major | P2 | Open | **Open** | Відсутній стовпець літери ECTS (блокує TC-26) |
| **#11** | `MOD-BUG-001` | `BL-20` | Major | P2 | Open | **Closed (verified)** | У v2 виправлено total >= 95 -> 'A' |
| **#12** | `MOD-BUG-002` | `BL-30` | Major | P2 | Open | **Reopened** | У v2 досі складний відсоток (81.0 замість 80.0) |
| **#13** | `MOD-BUG-003` | `BL-50` | Major | P2 | Open | **Reopened** | У v2 досі повертає -0.5 замість мінімуму 0.0 |
| **#14** | `MOD-BUG-004` | `BL-60` | Normal | P3 | Open | **Closed (verified)** | У v2 округлення HALF_UP до 1 десяткового знака (33.3) |
| **#15** | `MOD-BUG-005` | `BL-70` | Critical | P1 | Open | **Closed (verified)** | У v2 перевіряється верхня дата enrolEnd |
| **#16** | `MOD-BUG-006` | `BL-70` | Major | P2 | Open | **Closed (verified)** | У v2 виправлено enrolled < capacity |
| **#17** | `MOD-BUG-007` | `BL-70` | Critical | P1 | — (Passed in v1) | **New / Open** | Новий регресійний баг у v2: > замість >= (grade=60.0 -> false) |

## 3. Детальний звіт про новий регресійний дефект `MOD-BUG-007` (GitHub `#17`)

- **Заголовок:** `[MOD-BUG-007] [BL-70] [Регресія v2] EnrollmentValidator.prerequisiteMet: оцінка 60.0 вважається незарахованою через строгу нерівність '>'`
- **Тип:** Regression Defect (`Passed` у `eduportal:1.0.0` → `Failed` у `eduportal:2.0.0`)
- **Severity / Priority:** `Critical` / `P1`
- **Вимога SRS 1.1:** `BL-70` (передумовний курс складено з підсумком не менше 60 балів)
- **Клас та рядок:** `src/main/java/ua/kpi/tzyapz/eduportal/EnrollmentValidator.java:55`
- **Падаючий автотест:** `EnrollmentValidatorTest.prerequisiteMetBoundariesAroundSixty(double, boolean)[2]` (рядок `221`)

### Кроки відтворення
1. Зібрати й запустити модульні тести на версії `2.0.0`: `mvn clean test`.
2. Або викликати `EnrollmentValidator.prerequisiteMet(student, course)` для студента з оцінкою `60.0` за пререквізит `PREREQ-101`.

### Очікуваний vs Фактичний результат
- **Очікувано (`v1` і `BL-70`):** `true` (`60.0 >= 60.0`).
- **Фактично (`v2`):** `false` (`AssertionFailedError: expected: <true> but was: <false>`).

### Першопричина (`diff v1 → v2`)
```java
- return grade != null && grade >= PREREQUISITE_PASS;
+ return grade != null && grade > PREREQUISITE_PASS;
```

### Вплив на рішення про реліз
Дефект блокує зарахування студентів із точним прохідним балом `60.0` та порушує обов'язкові критерії **К1** (`0 Open Critical/Blocker`) і **К4** (`0 нових регресій`) → винесено рішення **NO-GO**.
