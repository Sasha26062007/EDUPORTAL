# Дошка задач Спринту 5 («Регресія і звіт про якість»)

- **Скрам-майстер:** Олександр Кираківський (`Kyrakivskyi0`)
- **Період спринту:** `2026-11-26` — `2026-12-02`
- **Статус спринту:** **Завершено (100% задач у Done)**

| ID | Задача | Виконавець (Роль S5) | Артефакти виходу | Статус |
|---|---|---|---|---|
| **S5-01** | Розробка плану регресійного тестування та фіксація критеріїв Go/No-Go (`К1–К4`) до прогону | Олександр Пархоменко (*Test Lead*) | [regression-plan.md](regression-plan.md) | Done |
| **S5-02** | Зняття базових звітів `surefire-v1`, оновлення коду до `eduportal:2.0.0`, запуск `surefire-v2` | Денис Бучинський (*SDET*) | [pom.xml](../../pom.xml), [surefire-v1/](surefire-v1/), [surefire-v2/](surefire-v2/) | Done |
| **S5-03** | Повторна ручна перевірка `TC-01..TC-15` на живому стенді Moodle Sandbox 5.3 | Денис Бучинський (*SDET*) | [regression-log.xlsx](regression-log.xlsx), [regression-log.md](regression-log.md) | Done |
| **S5-04** | Повторна ручна перевірка `TC-16..TC-30` на живому стенді Moodle Sandbox 5.3 | Олександр Панайотов (*Test Analyst*) | [regression-log.xlsx](regression-log.xlsx), [regression-log.md](regression-log.md) | Done |
| **S5-05** | Оновлення статусів GitHub Issues `#1–#16` та реєстрація регресії `#17 MOD-BUG-007` | Денис Бучинський (*SDET*) | [defects-regression.md](defects-regression.md), [github-issues-status-update.md](github-issues-status-update.md) | Done |
| **S5-06** | Побудова фінальної матриці простежуваності (40 вимог SRS 1.1), аналіз 6 непокритих NFR, розрахунок 7 метрик якості | Олександр Панайотов (*Test Analyst*) | [traceability-matrix.xlsx](traceability-matrix.xlsx), [traceability-matrix.md](traceability-matrix.md) | Done |
| **S5-07** | Збирання підсумкового звіту про якість (9 розділів + Executive Summary) у `.md`, `.docx`, `.pdf` | Олександр Пархоменко (*Test Lead*) + Панайотов О. *(розділ 8)* | [quality-report.md](quality-report.md), [quality-report.docx](quality-report.docx), [quality-report.pdf](quality-report.pdf) | Done |
| **S5-08** | Незалежний аудит узгодженості даних та формулювання 5 запитань «Ради директорів» | Володимир Костенко (*Auditor-Opponent*) | [auditor-opinion.md](auditor-opinion.md) | Done |
| **S5-09** | Створення підсумкової 10-слайдової презентації (`.pptx`, `.pdf`), ретроспектива 5 спринтів, фінальна рецензія та оновлення GitHub | Олександр Кираківський (*SM / Reviewer*) | [presentation.pptx](presentation.pptx), [presentation.pdf](presentation.pdf), [review-checklist.md](review-checklist.md), [retro-semester.md](retro-semester.md), [README.md](../../README.md) | Done |
| **S5-10** | Репетиція захисту: сухий прогін 10-слайдової презентації з дотриманням таймінгу 10 хв і закріпленням доповідачів | Олександр Кираківський (*SM / Reviewer*) + усі члени команди | [presentation.pdf](presentation.pdf), запис про репетицію нижче | Done |

---

## Запис про репетицію захисту (DoD §6, §3.9)

- **Дата проведення:** `2026-12-01`
- **Тривалість:** `10 хв` (сухий прогін повного 10-слайдового пакета, вкладено в регламент захисту)
- **Учасники:** усі 5 членів команди; доповідачі закріплені за слайдами 1–10 (див. нотатки доповідачів у `presentation.pptx`).
- **Результат:** таймінг дотримано, послідовність слайдів і метрики (`78` одиниць, `64/12/2`, `PR = 84,2%`, `NO-GO`) підтверджені; зауважень, що блокують захист, не виявлено.
