# Architecture Canvas

## 1. Value Proposition / Business Goals
Назначение: RetailCore — внутренняя платформа для оформления заказов, расчёта стоимости, доставки, оплаты.

Бизнес-цели трансформации:
| # | Цель | Горизонт |
|---|------|----------|
| G1 | Достоверная картина состояния | 3 месяца |
| G2 | Основа для трансформации | 3 месяца |
| G3 | Ускорить адаптацию; снизить сложность | средне-/долгосрочно |
| G4 | Выдерживать рост нагрузки | средне-/долгосрочно |
| G5 | Отказ от Oracle | долгосрочно |
| G6 | Новые сервисы (персонализация, партнёры) | ~1 год |
| G7 | Экосистема | долгосрочно |

Ключевое ограничение: на горизонте 3 мес. цель — управляемое понимание, не финальное перепроектирование.

## 2. Stakeholders
| Стейкхолдер | Роль |
|---|---|
| Руководство RetailCore | Заказчик трансформации |
| Команда заказов | Владельцы монолита |
| Команда логистики | Интеграционный контур |
| Команда платёжных интеграций | Платёжные сессии |
| Команда аналитики | Пайплайны, витрины (Python) |
| Эксплуатация и инфраструктура | On-prem ДЦ |
| Продажи, маркетинг, клиентский опыт | Потребители платформы |
| Поддержка | Ручные вмешательства |
| Финансы | Потребитель аналитики |
| Внешние партнёры | Маркетплейсы, платёжные, доставка |
| Носители устного знания | Отдельные сотрудники |

## 3. Core Functions
1. Оформление заказа (checkout) — наибольшее накопление исторической логики
2. Обработка заказа (пост-checkout)
3. Управление статусами заказа — формальный ЖЦ расходится с фактическим
4. Логистика и маршрутизация
5. Платежи
6. Промо/скидки
7. Аналитика и отчётность

## 4. Quality Requirements

Quality Requirements в данном проекте — это отражение GAP-ов, которые определяют архитектурное качество TO-BE. Каждый GAP связан с конкретным NFR и требует архитектурного решения.

| Quality Attribute | GAP | NFR | Описание проблемы | Архитектурное решение |
|---|---|---|---|---|
| **Доступность** | GAP-1 (RTO/RPO), GAP-2 (SLA/SLO) | NFR-01, NFR-03 | RTO/RPO не определены, SLA/SLO не заданы. Бизнес требует высокой доступности order flow, но нет количественных порогов. | Event Log в same DB tx; dual-layer status; canary deployment |
| **Устойчивость к пикам** | GAP-3 (RPS/TPS) | NFR-02 | Профиль пиковой нагрузки неизвестен (RPS обычный день / распродажа). On-prem ресурсы близки к пределу. | Event-driven decoupling; async external calls; circuit breaker |
| **Предсказуемая деградация** | GAP-4 (latency, degradation rules) | NFR-04, NFR-06 | Не определены режимы деградации при отказе внешних систем. Синхронные вызовы блокируют transaction. | Async fallback; circuit breaker; timeout; explicit degradation contract |
| **Масштабируемость** | GAP-5 (capacity planning) | NFR-05 | Ресурсы серверов близки к пределу. Горизонтальная масштабируемость не гарантирована. | Strangler Fig; independent deploy of Gateway/Read Model |
| **Управление данными** | GAP-6 (data volume), GAP-7 (retention) | NFR-07 | Десятки ТБ в Oracle. Несистемное архивирование. Аналитика конкурирует с OLTP. | Event Log partitioned; Read Model decouples analytics from OLTP; archive strategy |
| **Наблюдаемость** | GAP-7 (observability baseline) | NFR-08 | Correlation ID есть не везде. Root-cause analysis занимает 3 команды. Нет baseline метрик. | Event Log с correlation_id; Gateway metrics; Read Model staleness monitoring |
| **Консистентность** | GAP-4 (consistency model) | NFR-06 | Не определена модель транзакционной консистентности. Клиент, письмо, оператор — видят разные статусы. | Eventual consistency для Read Model; dual-layer status |
| **Золотой источник** | GAP-9 (golden source) | NFR-10 | Разные функции видят заказ по-разному. Нет canonical data model. | Event-driven canonical model; Order Read Model |
| **Изменяемость** | GAP-10 (lead time) | NFR-11 | Lead time изменений для новых промо/каналов не измерен. Промо-логика в коде + Oracle. | Policy pattern для каналов; Gateway для интеграций; Strangler Fig |
| **Импортозамещение** | GAP-8 (regulatory) | NFR-12 | Зависимость от Oracle. Business logic в PL/SQL. Нет регуляторных дедлайнов. | Repository pattern; abstraction layer; phased migration |
| **Метрики поддержки** | GAP-12 (support metrics) | — | Базовое значение «не измерено». AHT, доля сложных кейсов, число эскалаций — неизвестны. | Сбор на Этапе 0; интеграция с метриками успеха Этапа 2 |
| **Тех. долг** | GAP-14 (inventory) | — | Inventory Oracle-процедур и «временных, ставших постоянными» решений — qualitative только. | Инвентаризация на Этапе 0; dependency analysis перед extraction |

### 4.1. Архитектурные решения, связанные с quality requirements

| Решение | Атрибут качества | Обоснование | Риск |
|---|---|---|---|
| Event Log в Oracle (не Kafka) | Наблюдаемость, Масштабируемость | On-prem, ресурсы близки к пределу. Нельзя добавлять Kafka. Oracle уже есть. | Oracle-зависимость усиливается; throughput ограничен |
| OrderEventPublisher in-monolith | Надёжность, Изменяемость | Publishing в same DB transaction: strong consistency. No new deploy target. | Publisher добавляет overhead к createOrder (< 50ms) |
| CQRS Read Model | Наблюдаемость, Доступность | Decouples support от operational DB. Eventual consistency acceptable. | Staleness: eventual consistency |
| Integration Gateway | Изменяемость, Надёжность | Unified pattern for all partners. Decouples monolith от внешних систем. | Новый компонент для эксплуатации. Migration period: dual-write |
| Strangler Fig | Изменяемость, Надёжность | Incremental, reversible. Бизнес-ценность на каждом шаге. | Duplicated logic during migration; shadow comparison |

## 5. Architecture / Key Decisions & Building Blocks
- Монолит на Java — центральный оркестратор
- Централизованная БД Oracle — с бизнес-логикой в пакетах
- Python — аналитика
- .NET — интеграция через exchange tables
- Интеграции: REST + очереди + обмен через БД + batch
- Синхронная оркестрация в ядре
- Branching по каналу/региону в коде
- Длинные транзакции

## 6. Constraints
- On-prem, физические серверы, ресурсы близки к пределу (CON-04, CON-05)
- Десятки терабайт истории, несистемное архивирование (CON-05, GAP-7)
- Сильная связность монолита (PZ-01)
- Изменения в жёсткие сроки без пересмотра архитектуры (CON-10)
- Курс на отказ от Oracle (CON-09, GAP-8)
- 3 мес. без финального перепроектирования (CON-02)

## 7. Risks & Problem Zones
| # | Риск | Природа | Mitigation |
|---|------|---------|------------|
| R1 | Высокая связность монолита | Архитектурный | Bounded contexts, Strangler Fig |
| R2 | Бизнес-логика в Oracle | Архитектурный | Logic extraction перед DB migration |
| R3 | Oracle как SPOF | Инфраструктурный | Разгрузка через read model и event log |
| R4 | Фрагментированная логика статусов | Архитектурный | Order State Service (Wave 2) |
| R5 | Fallback промо с неполной эквивалентностью | Поведенческий | Explicit degradation contract |
| R6 | Нет единого интеграционного контура | Архитектурный | Integration Gateway (Wave 1) |
| R7 | Стяг sync/async в логистике | Поведенческий | Async fallback + circuit breaker |
| R8 | Нет канонической модели заказа | Данные | Event-driven canonical model |
| R9 | Аналитическая нагрузка на Oracle | Производительность | Separate analytics datastore |
| R10 | Длинные транзакции | Производительность | Shorten scope, async external calls |
| R11 | Каналозависимое поведение | Архитектурный | Channel adapters + policy pattern |
| R12 | Слабая наблюдаемость | Эксплуатационный | Event Log + correlation ID |
| R13 | Слабый lineage данных | Данные | Canonical event model |
| R14 | Ручные настройки маршрутизации | Процессный | Admin-facing configuration UI |
| R15 | Близость инфраструктуры к пределу | Инфраструктурный | Event-driven разгрузка OLTP |
| R16 | Отсутствие единого источника правды | Сквозной | Order Read Model (Wave 1) |
