# Анализ результатов интервью

## 1. Сводка по интервью (что новая информация дала каждая беседа)

| Источник | Ключевой вклад | Главное, что осталось неуточнённым |
|---|---|---|
| **Бизнес-заказчик (Дмитрий)** | Бизнес-цели трансформации, неприятие big-bang миграции, требование промежуточной ценности, важность стабильности checkout | Количественные NFR (GAP-01, GAP-02), владелец «золотого источника» данных (GAP-09) |
| **Клиентская поддержка (Ольга)** | Операционная картина «не-happy-path», болевые сценарии, зависимость от статуса, потребность в наблюдаемости | Доля сложных кейсов в числах (GAP-12), допустимое окно рассинхронизации статусов (GAP-08) |
| **Технический лидер (Андрей)** | Карта технического долга, фрагментация логики, hidden dependencies при выделении, RTO/RPO не заданы | Точные границы «вынесенного» из монолита, inventory Oracle-процедур (GAP-14) |
| **Логистика (Ирина)** | Интеграционные паттерны (REST/очереди/таблицы/batch), отсутствие единого контракта событий, дедупликация | SLA для внешних API-вызовов (GAP-10), точные метрики дедупликации |
| **Аналитика (Максим)** | Отсутствие канонической модели заказа, расхождение цифр, прямые SQL в Oracle, аналитика конкурирует с OLTP | Объём данных в Oracle (GAP-06), темпы роста |
| **Код (OrderProcessingService.java)** | Подтверждение всех ключевых проблем на уровне кода: 8 шагов в одном методе, синхронные внешние вызовы, прямые SQL, branching по каналам | Полный inventory всех сервисов (один класс) |
| **Диаграмма AS-IS (as-is.puml)** | Представление физической и логической архитектуры | Отмечена как потенциально неполная, упрощённые интеграции (GAP-13) |

## 2. Таблица анализа наблюдений

### Бизнес-заказчик (BF-1 до BF-8)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| BF-1 | интервью | «Трудно понять, сколько займёт задача и какие побочные эффекты» | Confirmed | Требуется снижение coupling: bounded contexts, API-контракты |
| BF-2 | интервью | Полная одномоментная миграция неприемлема | Confirmed | Strangler Fig pattern. Инкрементальная миграция |
| BF-3 | интервью | Решение без реалистичного пути внедрения не имеет ценности | Confirmed | Evolutionary, не revolutionary архитектура |
| BF-4 | интервью | Стабильность checkout критична для revenue | Confirmed | Checkout stabilization — first wave |
| BF-5 | интервью | Каналы — вариации общей модели, а не исключения | Confirmed | Channel abstraction layer + policy pattern |
| BF-6 | интервью | Разные функции видят одну кампанию по-разному | Confirmed | Canonical data model + single source of truth |
| BF-7 | интервью | «Добавление слоя оркестрации» — признак плохого подхода | Confirmed | Avoid distributed orchestration как новый coupling |
| BF-8 | интервью | Импортозамещение Oracle важно, но не ценой остановки | Confirmed | Oracle migration = long-term (12+ мес.), не first-wave |

### Клиентская поддержка (SO-1 до SO-6)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| SO-1 | интервью | «Карточка заказа — не единый источник правды» | Confirmed | Required: Order Read Model / CQRS query side |
| SO-2 | интервью | Клиент, письмо, оператор, склад — видят разные статусы | Confirmed | Unified status update mechanism с sync к потребителям |
| SO-3 | интервью | Поддержка компенсирует архитектурные пробелы процессом | Confirmed | Formalize tribal knowledge в трансформации |
| SO-4 | интервью | На распродажах растёт доля сложных заказов | Confirmed | Address peak-load resilience |
| SO-5 | интервью | Абстракция для клиента, детализация для оператора | Confirmed | Customer-facing + operator-facing status views |
| SO-6 | интервью | Один вопрос требует трёх команд — архитектурная стоимость | Confirmed | Bounded contexts aligned с team ownership (Conway's Law) |

### Технический лидер (DT-1 до DT-8)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| DT-1 | интервью | Монолит — центральная точка оркестрации | Confirmed | Decoupling требует извлечения orchestrator |
| DT-2 | интервью | Цена, промо, статусы — самые сложные. Несколько механизмов расчёта | Confirmed | Consolidate pricing/promo в single domain service |
| DT-3 | интервью | Fallback не всегда совпадает. Бизнес знает, но терпит | Confirmed | Explicit degradation contract с measurable bounds |
| DT-4 | интервью | Значительная часть бизнес-логики в Oracle-процедурах | Confirmed | Oracle migration = logic extraction + DB replacement |
| DT-5 | интервью | Вынос куска обнаруживает 5 скрытых зависимостей | Confirmed | Dependency analysis before extraction |
| DT-6 | интервью | Длинные транзакции. На распродажах чувствуется | Confirmed | Shorten transaction scope; external calls → async |
| DT-7 | интервью | Correlation IDs есть не везде | Confirmed | Correlation ID injection at entry point |
| DT-8 | интервью | «Я бы не трогал payment orchestration и core order create» | Confirmed | First wave — peripheral domains, not core checkout |

### Логистика (DI-1 до DI-5)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| DI-1 | интервью | Смесь REST, очередей, таблиц, batch для каждой интеграции | Confirmed | Unified integration layer с standard patterns |
| DI-2 | интервью | Правила маршрута распределены по коду, конфигам, Oracle | Confirmed | Consolidate routing rules в single domain/service |
| DI-3 | интервью | Настройки часто правятся руками, иногда ночью | Confirmed | Admin-facing configuration UI |
| DI-4 | интервью | Дедупликация и идемпотентность по-разному | Confirmed | Standardize на at-least-once с idempotent consumers |
| DI-5 | интервью | Внешний партнёр долго молчит → дубли заявок | Confirmed | Timeout + circuit breaker + async fallback |

### Аналитика (DA-1 до DA-4)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| DA-1 | интервью | Нет единой канонической модели заказа | Confirmed | Canonical event model |
| DA-2 | интервью | Прямые SQL в Oracle + staging + API + CSV | Confirmed | Separate analytics datastore |
| DA-3 | интервью | Один заказ выглядит по-разному отsources | Confirmed | Event-driven analytics update |
| DA-4 | интервью | Проблемы аналитики — симптомот operational контура | Confirmed | Clear separation operational/analytical workloads |

### Код (OrderProcessingService.java) (AR-1 до AR-6)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| AR-1 | код | Все 8 шагов createOrder в одном методе | Confirmed | Decompose into domain services |
| AR-2 | код | Прямые SQL через LegacySqlExecutor | Confirmed | Move business logic из SQL |
| AR-3 | код | if ("MARKETPLACE".equals) — hardcoded channel logic | Confirmed | Strategy pattern для channel-specific behavior |
| AR-4 | код | Прямая запись в INT_ORDER_EXPORT staging table | Confirmed | Replace DB exchange с event-based integration |
| AR-5 | код | Синхронные вызовы deliveryGateway и paymentGateway | Confirmed | Async external calls или saga pattern |
| AR-6 | код | Нет circuit breaker / timeout / retry | Confirmed | Resilience patterns (circuit breaker, timeout, bulkhead) |

### Диаграмма AS-IS (as-is.puml) (AS-1 до AS-4)

| ID | Источник | Наблюдение | Статус | Вывод |
|---|---|---|---|---|
| AS-1 | диаграмма | Oracle — central data hub для всех subsystems | Confirmed | Oracle — primary constraint для horizontal scaling |
| AS-2 | диаграмма | AsyncBatch между Monolith и Python/.NET | Confirmed | Replace batch с event stream для real-time |
| AS-3 | диаграмма | WebShop, AdminTools, Marketplaces → CheckoutAPI | Confirmed | Channel-specific adapters перед CheckoutAPI |
| AS-4 | диаграмма | BIReports → Oracle напрямую | Confirmed | Analytics read replica или data warehouse |

## 3. Зафиксированные противоречия и напряжения

| ID | Между кем | Суть | Как разрешать |
|---|---|---|---|
| Δ-01 | Бизнес ↔ Поддержка (приоритет наблюдаемости) | Бизнес хочет скорости, поддержка — прозрачности. Архитектура не предусматривает наблюдаемость как feature. | Добавить observability в NFR как требование уровня функциональности (FR-11, FR-12) |
| Δ-02 | Бизнес-формулировка ↔ операционная реальность | «Каналы — вариации общей модели» (BF-5) vs код с branching по каналам (AR-3). Формальная модель не отражает фактическое поведение. | Выделить channel-specific adapters какbounded context |
| Δ-03 | Гипотеза о new сервисах (бизнес) ↔ инфраструктурный потолок | Бизнес хочет платформу для новых сервисов, но on-prem ресурсы близки к пределу (NFR-05). | Сначала разгрузка через event-driven и separation of concerns |
| Δ-04 | Желание скорости (бизнес) ↔ потолок интеграций (логистика) | Бизнес хочет faster time-to-market, логистика — ad-hoc интеграции без единого контракта. | Integration Gateway как Enabler (NFR-07) |
| Δ-05 | Формальный жизненный цикл (документация) ↔ фактическое поведение (статусы) | Документация описывает линейный путь new→delivered, но код и интервью показывают 5+ параллельных state machines. | Явная state-machine в Order State Service (TP-2) |

## 4. Статус закрытия архитектурно значимых пробелов

| ID | Пробел | У кого уточнять | Статус | Категория | Обоснование |
|---|---|---|---|---|---|
| GAP-01 | RTO/RPO не определены | Бизнес-заказчик, эксплуатация | Gap | Надёжность | — |
| GAP-02 | SLA/SLO системы не заданы | Бизнес-заказчик, Operations Team | Gap | Надёжность | — |
| GAP-03 | RPS/TPS/p95/p99 для checkout | Команда заказов, Operations Team | Gap | Надёжность | — |
| GAP-04 | Допустимая задержка (latency) | Команда заказов, архитектура | Gap | Надёжность, Производительность | — |
| GAP-05 | Capacity planning | Инфраструктурная команда | Gap | Производительность | — |
| GAP-06 | Data volume и архивация | Инфраструктурная команда, DBA | Gap | Производительность | — |
| GAP-07 | Observability baseline | Tech lead | Gap | Наблюдаемость | — |
| GAP-08 | Модель транзакционной консистентности | Tech lead, бизнес-заказчик | Gap | Наблюдаемость | — |
| GAP-09 | Золотой источник данных | Спонсор, Аналитика | Gap | Наблюдаемость | — |
| GAP-10 | Lead time — current deployment time | Tech lead, команда заказов | Gap | Изменяемость | — |
| GAP-11 | Импортозамещение и регуляторика | Юридическое подразделение, бизнес | Gap | Технологические ограничения | — |
| GAP-12 | Метрики поддержки (support metrics) | Руководитель поддержки | Future Stage 0 | Процессы | Базовое значение «не измерено». Сбор метрик (AHT, доля сложных кейсов, число эскалаций) включён в задачи Этапа 0 (Наблюдаемость) migration-roadmap.md. Этот пробел **не блокирует** проектирование архитектуры TO-BE — метрики являются **результатом** трансформации, а не её входным требованием. Решено: не «Won't fix», а «отложено на Этап 0». |
| GAP-13 | Полнота AS-IS диаграммы | Tech lead | Закрыто triangulation | Процессы | Диаграмма помечена как «потенциально неполная». Восполняется кросс-валидацией по 3+ источникам в as-is-analysis.md. |
| GAP-14 | Inventory tech debt | Tech lead | Future Stage 0 | Технологические ограничения | Запрашиваем у Tech Lead (DT-2). Заполняется на Этапе 0 инвентаризацией. Не блокирует TO-BE архитектуру. |

## 5. Выводы итерации

1. **Главное бизнес-требование** — управляемость изменений, не переписывание системы
2. **Заказной контур подтверждён** как зона высшего архитектурного приоритета
3. **Наблюдаемость и прослеживаемость** заказа из «технической детали» превратились в требование уровня функциональности (FR-11, FR-12, FR-13)
4. **«Не-happy-path»** — это не края, а существенная и дорогая часть операционной нагрузки
5. **Ключевой дефицит** — количественные NFR (GAP-01…GAP-11). Все числовые пороги — TBD до закрытия пробелов
6. **Особость каналов/маркетплейсов** отмечена с двух сторон: бизнес-цель (вариации) vs фактическое поведение (ветвления в коде)
