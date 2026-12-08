# Статус реализации UX в текущем прототипе

Документ отделяет фактический demo-код от целевого UX.

## Реализовано в демо

| Возможность | Реализация |
|---|---|
| Четыре SPA-раздела | `catalog-view`, `profile-view`, `provider-view`, `admin-view` |
| Каталог и фильтры | `renderCatalog`, `GET /api/catalog` |
| Пополнение тестового баланса | `topUp`, `POST /api/topup` |
| Бронирование и эскроу | `POST /api/book`; wallet, booking, escrow, node, credentials |
| SSH-доступ | создаётся в `BookNode` |
| Запуск/завершение | `POST /api/start-session`, `POST /api/complete-session` |
| Четыре графика | CPU, RAM, GPU temperature, Disk I/O |
| Инцидент и snapshots | `POST /api/report-issue`, `metrics_snapshots` |
| Кабинет поставщика | provider bookings и metrics endpoints |
| Арбитраж | disputes, details, `POST /api/admin/resolve` |
| Чат как UI-прототип | `frontend/js/chat.js`, сообщения локальные |

## Упрощено или эмулируется

| Возможность | Ограничение |
|---|---|
| Таймер | локальный `hours * 10 * 1000`, серверный `expiresAt` не возвращается |
| Активная телеметрия | `charts.js` создаёт точки через `Math.random()`; snapshots отправляются при споре |
| Пополнение | endpoint напрямую увеличивает баланс, без платёжного шлюза |
| Идемпотентность | ключ генерируется сервером, клиентский ключ не передаётся |
| HTTP-ошибки | demo использует преимущественно 400/500; 402/409/410/502 — целевой контракт |
| Чат | нет backend endpoint и хранения сообщений |
| Доступность | отсутствуют полноценные focus trap, `aria-live`, semantic controls |

## Не реализовано в demo

Регистрация/OAuth/KYC, реальная банковская оплата, server-side chat API,
production Node Agent/gRPC, серверная синхронизация таймера и фактическое
тестирование участниками.

