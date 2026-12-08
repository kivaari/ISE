# Матрица покрытия задания

Статусы: **R** — реализовано и проверяемо в демо; **P** — спроектировано, но
упрощено или эмулируется; **N** — не входит в текущий scope.

| Требование | Артефакт | Статус | Доказательство/оговорка |
|---|---|---:|---|
| Vision, акторы, задачи | `ITER7.md`, `personas-tasks.md` | R/P | три персоны и приоритеты |
| Персоны | `personas-tasks.md` | R | клиент, поставщик, арбитр |
| A–B shift | `personas-tasks.md` | R | для всех трёх акторов |
| Матрица частота/важность | `personas-tasks.md` | R | шкала 1–10 |
| 3–5 целей удобства | `personas-tasks.md` | P | цели заданы, фактические данные — в usability report |
| Два CJM | `cjm-traceability.md` | R/P | клиентский и поставщицкий потоки |
| Раскадровка | `storyboards.md` | P | покадровая схема двух потоков |
| Навигационная структура | `navigation.md` | R | flowchart и состояния |
| Карта состояний | `navigation.md` | R/P | happy path и ошибки |
| Wireframe ключевого потока | `cloudberries-client.svg` | P | каталог и бронь |
| Wireframe активной сессии | `cloudberries-session.svg` | P | active/dispute/error |
| Wireframe поставщика и арбитра | `cloudberries-provider.svg`, `cloudberries-arbitrator.svg` | P | drill-down и verdict |
| Связь UI с моделью | `ITER7.md`, `class-model.md` | R/P | логическая BCE-модель |
| Источник данных и бизнес-правило | `cjm-traceability.md` | R/P | screen → API → entity → message |
| ADR | `docs/adr/ADR-UI-001..005.md` | R/P | общие и сценарные решения |
| 10 эвристик Nielsen | `heuristic-review.md` | P | severity 0–4 и решения |
| ISO 9241-110 | `wcag-checklist.md`, `heuristic-review.md` | P | принципы и проверки |
| WCAG 2.2 AA | `wcag-checklist.md` | P | часть требует проверки браузером |
| Внешняя оценка | `usability-report.md` | P | протокол, без выдуманных цифр |
| Коридорный тест | `usability-report.md` | P | задания, метрики, severity |
| Синхронизация с кодом | `implementation-status.md` | R | endpoints и ограничения |

