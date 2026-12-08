# Логическая BCE-модель интерфейса

Диаграмма показывает логические роли интерфейсных объектов. `Boundary` не
означает буквальный Go-класс: в текущем demo это HTML-view и функции `ui.js`, а
`Control` — handler/use-case boundary backend.

```mermaid
classDiagram
  class CatalogView <<boundary>>
  class NodeModal <<boundary>>
  class ClientDashboard <<boundary>>
  class ProviderDashboard <<boundary>>
  class ArbitrationPanel <<boundary>>
  class ProfileView <<boundary>>
  class IssueAction <<boundary>>
  class CatalogHandler <<control>>
  class BookingHandler <<control>>
  class SessionHandler <<control>>
  class DisputeHandler <<control>>
  class WalletHandler <<control>>
  class AgentHandler <<control>>
  class ProviderHandler <<control>>
  class ArbitrationHandler <<control>>
  class Node <<entity>>
  class Booking <<entity>>
  class Wallet <<entity>>
  class Escrow <<entity>>
  class Telemetry <<entity>>
  class MetricsSnapshot <<entity>>
  class Dispute <<entity>>
  class AccessCredentials <<entity>>
  class HardwareSpecs <<entity>>
  ProfileView --> WalletHandler
  WalletHandler --> Wallet
  CatalogView --> CatalogHandler
  CatalogHandler --> Node
  NodeModal --> BookingHandler
  BookingHandler --> Node
  BookingHandler --> Booking
  BookingHandler --> Wallet
  BookingHandler --> Escrow
  BookingHandler --> AccessCredentials
  ClientDashboard --> SessionHandler
  SessionHandler --> Booking
  SessionHandler --> Telemetry
  Telemetry --> MetricsSnapshot
  ProviderDashboard --> ProviderHandler
  ProviderDashboard --> AgentHandler
  ProviderHandler --> Booking
  ProviderHandler --> MetricsSnapshot
  AgentHandler --> Node
  AgentHandler --> HardwareSpecs
  IssueAction --> DisputeHandler
  DisputeHandler --> Dispute
  DisputeHandler --> MetricsSnapshot
  ArbitrationPanel --> ArbitrationHandler
  ArbitrationHandler --> Dispute
  ArbitrationHandler --> Escrow
```

| Boundary | Источник данных | Правило | Кто проверяет |
|---|---|---|---|
| `CatalogView` | `GET /api/catalog` | busy нода не выбирается | `CatalogHandler` |
| `NodeModal` | Node + reviews | цена показывается до действия | `BookingHandler` |
| `ClientDashboard` | bookings + локальный telemetry state | целевой статус — от backend; demo временно меняет локальный state до/после запроса | `SessionHandler` |
| `ProviderDashboard` | provider bookings/metrics | метрики загружаются по требованию | `ProviderHandler` (логическая роль; в demo — provider handler-функции) |
| `ArbitrationPanel` | dispute details | целевой UI подтверждает verdict после успешного ответа | `ArbitrationHandler` |

`Escrow` соответствует таблице `escrow_transactions`, а `Telemetry` —
`telemetry_sessions`. Это логические имена сущностей, единые с `ITER7.md`.
Метрики активной сессии генерируются в браузере; сохраняемые `MetricsSnapshot`
не следует считать независимо измеренными сервером доказательствами.

