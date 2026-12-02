# Спринт 5: Регресія і підсумковий звіт про якість (`v1 → v2`)

**Проєкт:** LMS «ЕдуПортал» (`EduGuard`, Команда F, група ФБ-44)  
**Версія модуля під тестуванням:** `ua.kpi.tzyapz:eduportal:2.0.0` + живий стенд `https://sandbox.moodledemo.net` (Sandbox 5.3)  
**Підсумкове рішення релізу:** **NO-GO** (виявлено Critical-регресію `#17 MOD-BUG-007` та невиправлені `#12`, `#13`)

---

## Склад команди та розподіл ролей у Спринті 5

| Учасник | Роль у Спринті 5 | Основні артефакти |
|---|---|---|
| **Олександр Пархоменко** (`Parkhomenko0`) | Керівник тестування (*Test Lead*) | [regression-plan.md](regression-plan.md), [quality-report.docx](quality-report.docx), [quality-report.pdf](quality-report.pdf), [quality-report.md](quality-report.md) |
| **Денис Бучинський** (`Denchik`) | Інженер з тестування / *SDET* | Оновлення коду до `v2`, [surefire-v1/](surefire-v1/), [surefire-v2/](surefire-v2/), `TC-01..TC-15`, [defects-regression.md](defects-regression.md), [github-issues-status-update.md](github-issues-status-update.md) |
| **Олександр Панайотов** (`5ani0chek`) | Тест-аналітик (*Test Analyst*) | [traceability-matrix.xlsx](traceability-matrix.xlsx), [traceability-matrix.md](traceability-matrix.md), `TC-16..TC-30`, Розділ 8 звіту |
| **Володимир Костенко** (`Vov4ik`) | Аудитор-опонент (*Auditor*) | [auditor-opinion.md](auditor-opinion.md) (звірка метрик і 5 запитань «Ради директорів») |
| **Олександр Кираківський** (`Kyrakivskyi0`) | Скрам-майстер / Рецензент (*SM*) | [presentation.pptx](presentation.pptx), [presentation.pdf](presentation.pdf), [review-checklist.md](review-checklist.md), [tasks.md](tasks.md), [retro-semester.md](retro-semester.md) |

---

## Ключові цифри релізу `v2` (`2026-12-02`)

- **Регресійний набір (78 од.):** `64 Passed`, `12 Failed`, `2 Blocked` → виконано `76/78` (**97.4%**), **Pass Rate = 84.2%**, **Automation Share = 61.5%** (`48/78`).
- **Покриття SRS 1.1:** **34 / 40 (85.0%)**; High-вимоги: **22 / 23 (95.7%)** (непокриті 6 NFR: `P-20, S-10, U-10, U-20, D-10, D-20`).
- **Дефекти (`#1–#17`):** **5 закрито** (`#3` not reproducible; `#11, #14, #15, #16` verified), **12 активні** (`9 Open` демо, **`2 Reopened`** `#12, #13`, **`1 New Critical Regression`** `#17 MOD-BUG-007`).

---

## Повний навігатор по артефактах `docs/sprint5/`

- **Планування та організація:** [regression-plan.md](regression-plan.md) · [tasks.md](tasks.md) · [review-checklist.md](review-checklist.md) · [retro-semester.md](retro-semester.md)
- **Докази прогонів і журнали:** [regression-log.xlsx](regression-log.xlsx) · [regression-log.md](regression-log.md) · [surefire-v1/](surefire-v1/) · [surefire-v2/](surefire-v2/)
- **Дефекти:** [defects-regression.md](defects-regression.md) · [github-issues-status-update.md](github-issues-status-update.md)
- **Простежуваність і метрики:** [traceability-matrix.xlsx](traceability-matrix.xlsx) · [traceability-matrix.md](traceability-matrix.md)
- **Підсумкові документи для захисту:** [quality-report.pdf](quality-report.pdf) · [quality-report.docx](quality-report.docx) · [quality-report.md](quality-report.md) · [auditor-opinion.md](auditor-opinion.md) · [presentation.pdf](presentation.pdf) · [presentation.pptx](presentation.pptx)
