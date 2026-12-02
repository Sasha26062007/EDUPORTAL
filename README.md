# LMS «ЕдуПортал» (Команда F — `EduGuard`)

Навчальний проєкт із дисципліни **«Технології забезпечення якості програмних засобів» (ТЗЯПЗ)**, група ФБ-44.  
**Поточний етап:** [Спринт 5 — Регресія і фінальний звіт про якість (`v1 → v2`)](docs/sprint5/README.md) · **Вердикт релізу `eduportal:2.0.0`:** **`NO-GO`**

---

## Зведена архітектура тестованої системи

| Контур | Об'єкт тестування | Версія / Адреса | Результат у Спринті 5 |
|---|---|---|---|
| **Web UI (Moodle LMS)** | Демо-система LMS «ЕдуПортал» | `https://sandbox.moodledemo.net` (Sandbox 5.3) | `TC-01..30`: **19 Passed, 9 Failed, 2 Blocked** (`#3` закрито, `#1,#2,#4–#10` Open) |
| **Бізнес-логіка (Java 17)** | Пакет `ua.kpi.tzyapz.eduportal` (`GradeCalculator`, `QuizScorer`, `EnrollmentValidator`) | `ua.kpi.tzyapz:eduportal:2.0.0` (`v2`) | **37 методів (64 прогони):** `34/37 Passed` (`61/64` прогони), `3 Failed` (`#12, #13, #17`) |
| **UI-автоматизація** | 4 класи Selenium WebDriver (`@Tag("ui")`) + 7 Page Objects | JDK 17, Selenium `4.27.0`, Chrome | **11 / 11 Passed (100%)** |

---

## Ротація ролей команди по всіх 5 спринтах

| Учасник (GitHub) | Спринт 1 | Спринт 2 | Спринт 3 | Спринт 4 | Спринт 5 *(фінал)* |
|---|---|---|---|---|---|
| **Олександр Панайотов** (`5ani0chek`) | ІТ / Вимоги | Test Lead | Скрам-майстер / Рецензент | Аудитор-опонент | **Тест-аналітик (Test Analyst)** |
| **Олександр Пархоменко** (`Parkhomenko0`) | — | Аудитор-опонент | Інженер з тестування | Тест-аналітик | **Керівник тестування (Test Lead)** |
| **Денис Бучинський** (`Denchik`) | Лід + SM | Тест-аналітик | Керівник тестування | Скрам-майстер / Рецензент | **Інженер з тестування / SDET** |
| **Володимир Костенко** (`Vov4ik`) | Тест-аналітик | Інженер з тестування | Тест-аналітик | Керівник тестування | **Аудитор-опонент** |
| **Олександр Кираківський** (`Kyrakivskyi0`) | — | Скрам-майстер / Рецензент | Аудитор-опонент | Автоматизатор (SDET) | **Скрам-майстер / Рецензент** |

---

## Навігація по спринтах

- **Спринт 1 (Старт і концепція продукту):** [docs/sprint1/product.md](docs/sprint1/product.md) · [docs/sprint1/tasks.md](docs/sprint1/tasks.md) · [docs/team/charter.md](docs/team/charter.md)
- **Спринт 2 (Інспекція вимог і планування):** [docs/sprint2/SRS-1.1.md](docs/sprint2/SRS-1.1.md) *(40 вимог, DEF-01..24)* · [docs/sprint2/test-plan.md](docs/sprint2/test-plan.md) · [docs/sprint2/README.md](docs/sprint2/README.md)
- **Спринт 3 (Ручне функціональне тестування):** [docs/sprint3/test-cases.md](docs/sprint3/test-cases.md) *(TC-01..TC-30)* · [docs/sprint3/bug-reports.md](docs/sprint3/bug-reports.md) *(BUG-001..010)* · [docs/sprint3/README.md](docs/sprint3/README.md)
- **Спринт 4 (Автоматизація JUnit 5 + Selenium):** [docs/sprint4/README.md](docs/sprint4/README.md) · [docs/sprint4/automation-plan.md](docs/sprint4/automation-plan.md) · [docs/sprint4/surefire-summary.md](docs/sprint4/surefire-summary.md)
- **Спринт 5 (Регресія `v2`, аудит та звіт):**
  - Головний хаб спринту: [docs/sprint5/README.md](docs/sprint5/README.md)
  - Підсумковий звіт якості: [quality-report.pdf](docs/sprint5/quality-report.pdf) · [quality-report.docx](docs/sprint5/quality-report.docx) · [quality-report.md](docs/sprint5/quality-report.md)
  - Презентація для захисту: [presentation.pdf](docs/sprint5/presentation.pdf) · [presentation.pptx](docs/sprint5/presentation.pptx)
  - Матриця простежуваності і метрики: [traceability-matrix.xlsx](docs/sprint5/traceability-matrix.xlsx) · [traceability-matrix.md](docs/sprint5/traceability-matrix.md)
  - Журнал регресії та дефекти: [regression-log.xlsx](docs/sprint5/regression-log.xlsx) · [defects-regression.md](docs/sprint5/defects-regression.md) · [auditor-opinion.md](docs/sprint5/auditor-opinion.md)

---

## Ключові метрики Спринту 5 (`v2`)

| Метрика | Значення | Пояснення |
|---|---:|---|
| **Покриття вимог SRS 1.1 (`C`)** | **85.0%** (`34/40`) | 100% `F`, `GUI`, `BL`; `High`: **95.7%** (`22/23`, не покрито `S-10`) |
| **Загальний `Pass Rate` (`v2`)** | **84.2%** (`64/76`) | У `v1` було `78.9%` (`60/76`); 2 кейси `TC-16, TC-26` Blocked |
| **Рівень автоматизації (`A`)** | **61.5%** (`48/78`) | 37 методів JUnit 5 (64 прогони Surefire) + 11 Selenium UI |
| **Дефекти (`#1–#17`)** | **5 Closed / 12 Open** | Модуль: 4 закрито (`#11,#14,#15,#16`), 2 Reopened (`#12,#13`), **1 Critical регресія (`#17`)** |
| **Вердикт Go / No-Go** | **NO-GO** | Провалено `К1` (`#17,#5`), `К2 High`, `К3` (`84.2% < 90%`), **`К4 VETO` (`#17`)** |

---

## Локальний запуск автотестів

```powershell
# Модульні юніт-тести JUnit 5 (швидкий прогін, 64 Surefire-запуски, виключає UI)
mvn clean test

# Повний прогін включно з Selenium WebDriver UI (потрібен Chrome + доступ до sandbox.moodledemo.net)
mvn clean test -DexcludedGroups=none
```
