# Трансформация и целевая архитектура — RetailCore

## 0. Паспорт документа

| Поле | Значение |
|---|---|
| Название проекта | RetailCore — трансформация платформы управления заказами |
| Бизнес-сценарий | Управление заказами: оформление, обработка, доставка, оплата |
| Горизонт целевой архитектуры | Промежуточное состояние через 6–9 месяцев (первый этап) |
| Автор | Solution Architect |
| Дата | 30.11.2026 |
| Версия | 1.0 |
| Связанные документы | migration-roadmap.md, cutover-plan.md |

---

## 1. Краткое резюме трансформации

В рамках проекта RetailCore система должна поддержать сценарий устойчивого управления заказами и достичь эффекта: предсказуемая обработка, прозрачность данных, снижение нагрузки на монолит. В текущем состоянии этому мешают: длинный transaction в createOrder (8 шагов, синхронные вызовы), распределённая state machine статусов без единого источника, интеграции через shared DB без единого контракта, аналитика конкурирует с OLTP за Oracle.

Для первого этапа выбраны точки трансформации: Event Capture Layer (TP-3), Integration Gateway (TP-1), Order Read Model (TP-4). Целевая архитектура не заменяет всю легаси-систему сразу, а вводит append-only Event Log, unified integration gateway и CQRS read-модель, позволяя проверить результат по метрикам снижения MTTR, доли интеграций через Gateway и согласованности отчётов.

---

## 2. Бизнес-цель и критерии успеха

| Элемент | Описание |
|---|---|
| Бизнес-цель | Повысить управляемость трансформации: достоверная картина состояния, снижение операционных потерь, основа для новых сервисов |
| Пользовательская ценность | Оператор видит единую карточку заказа; клиент получает корректный статус; бизнес — согласованные цифры |
| Операционный эффект | Снижение ручных операций, ускорение интеграции партнёров, снижение нагрузки на Oracle |
| Горизонт проверки | Через 6–9 месяцев после внедрения первого этапа трансформации |
| Ограничения результата | Не переписываем core checkout; не мигрируем Oracle в этом этапе; не внедряем Kafka |

### 2.1. Метрики успеха

| Метрика | Базовое значение AS-IS | Целевое значение TO-BE | Источник данных | Частота контроля |
|---|---|---|---|---|
| MTTR по обращениям поддержки | Не измерено (GAP-12; baseline собирается на Этапе 0) | Снижение на 30% | Support tickets | Еженедельно |
| % интеграций через Gateway | 0% (staging tables) | ≥ 50% | Gateway audit logs | Ежедневно |
| Задержка checkout при аналитических запросах | Деградация (DA-2) | Без деградации | Monitoring dashboard | Ежедневно |
| % заказов с complete event history | 0% (DT-7) | ≥ 80% | Event Log query | Ежедневно |
| Время от создания заказа до события | Не измерено (baseline собирается на Этапе 0) | < 1 сек | Event Log timestamp | Ежедневно |
| Кол-во ручных операций по exception | Не измерено (SO-3; baseline собирается на Этапе 0) | Снижение на 20% | Support tickets | Еженедельно |

---

## 3. Краткое описание AS-IS

| Область | Текущее состояние | Почему это важно для трансформации |
|---|---|---|
| Бизнес-процесс | CreateOrder: 8 последовательных шагов в одном методе (AR-1), 3 sync внешних вызова в одной DB transaction. Фактический ЖЦ заказа расходится с документацией (SO-2). | Длинные транзакции блокируют order row на 60+ секунд при timeouts внешних вызовов (PZ-01). |
| Компоненты | Java-монолит — центральный оркестратор. Oracle — OLTP + stored procedures + staging tables. Python analytics и .NET integration service — sidecar-компоненты. | Все компоненты конкурируют за Oracle (PZ-06). Высокая связность монолита (R1). |
| Данные | Десятки ТБ в Oracle. Нет канонической модели заказа (DA-1). Разные функции видят заказ по-разному (BF-6). | Аналитические запросы деградируют OLTP (DA-2). Расхождения цифр между маркетингом/финансами/операциями (PZ-08). |
| Интеграции | REST + очереди + обмен через БД + batch. Каждая интеграция — свой паттерн (DI-1). Нет единого контракта событий. | Integration layer — anti-pattern: Каждая интеграция со своими семантиками (PZ-04). |
| Эксплуатация | Correlation ID есть не везде (DT-7). RTO/RPO/SLA не заданы (GAP-01, GAP-02). Поддержка компенсирует архитектурные пробелы процессом (SO-3). | Root-cause analysis затруднён. Нет метрик для валидации трансформации. |

---

## 4. Ограничения и допущения

| Тип | Формулировка | Влияние на архитектуру |
|---|---|---|
| **Техническое** | On-premise, физические серверы, ресурсы близки к пределу (CON-05) | Нельзя добавлять тяжёлую инфраструктуру (Kafka, K8s) в Wave 1-2 |
| **Техническое** | Ядро на Java + Oracle; бизнес-логика в PL/SQL (LO-2.1, LO-2.2) | Миграция Oracle = долгосрочная цель (12+ мес.), не Wave 1 |
| **Техническое** | Прямые SQL-вызовы из Java-кода (LegacySqlExecutor) (LO-2.3) | Новый компонент должен писать события в Oracle без breaking change |
| **Бизнес** | Нельзя останавливать бизнес (CON-01, LO-1.1) | Инкрементальный Strangler Fig; parallel run + shadow |
| **Бизнес** | Каждый этап должен давать промежуточную ценность (CON-03, LO-1.3) | Каждая точка трансформации = измеримый эффект |
| **Организационное** | Знания у отдельных сотрудников, bus-factor (LO-3.2) | Event Log становится единым источником для всех команд |
| **Допущение** | Core checkout — наиболее критичный path (AS-01) | НЕ трогаем в Wave 1-2 (DT-8) |
| **Допущение** | Event Log в Oracle достаточен для Wave 1 (AS-05) | У upgrade до Kafka в Wave 3 |

---

## 5. Препятствия первого релиза

| Препятствие | Где проявляется | Влияние на бизнес / пользователя | Можно изменить сейчас? | Решение |
|---|---|---|---|---|
| P-1. 8 шагов createOrder в одном методе, sync внешние вызовы в одной транзакции | Java-монолит, CheckoutAPI | Блокировка order row на 60+ сек при timeout внешних вызовов. Деградация на пиках (NFR-2.1) | Частично: можно добавить publisher, не меняя логику | **TP-3: Event Capture Layer** |
| P-2. Распределённая state machine статусов. Нет единого orchestrator | OrderProc, PaymentOrch, StatusMgmt, batch-процедуры | Клиент, письмо, оператор, склад — видят разные статусы (SO-2). Затруднён root-cause analysis | Да: добавить event-driven status model | **TP-4: Order Read Model** |
| P-3. Интеграции через staging tables. Нет единого контракта | Монолит → INT_ORDER_EXPORT → .NET | Ручные операции, дубли, отсутствие idempotency (DI-4). Slow partner onboarding | Да: вынести в отдельный Gateway | **TP-1: Integration Gateway** |
| P-4. Аналитика конкурирует с OLTP за Oracle | Python Jobs → Oracle (direct SQL) | Деградация checkout при тяжёлых отчётах (DA-2). Нет канонической модели | Частично: read-модель разгрузит Oracle от аналитики | **TP-4: Order Read Model** |
| P-5. Отсутствие сквозной трассировки заказа | Все компоненты | Root-cause analysis занимает 3 команды (SO-6). Нет correlation IDs (DT-7) | Да: Event Log с correlation_id | **TP-3: Event Capture Layer** |

---

## 6. Точки трансформации

### TP-3: Event Capture Layer

| Поле | Значение |
|---|---|
| Название | Event Capture Layer (OrderEventPublisher + Event Log) |
| Какой бизнес-цели помогает? | Прозрачность данных и предсказуемость обработки |
| Где находится в AS-IS? | В монолите: createOrder метод без publish-событий |
| Что именно плохо работает? | 8 шагов в одном методе (AR-1). Нет событий для downstream consumers. Аналитика и поддержка читают из Oracle напрямую. |
| Что изменится в TO-BE? | OrderEventPublisher публикует OrderCreated, OrderConfirmed и др. События в EVENT_LOG table (append-only, same DB transaction). |
| Что не меняется на этом этапе? | Бизнес-логика createOrder. Oracle остаётся OLTP. Payment session — синхронный вызов. |
| Какие ограничения учитываются? | On-prem, ресурсы близки к пределу. Нельзя добавлять Kafka. Oracle уже есть. |
| Как проверяем результат? | % заказов с complete event history ≥ 80% (метрика C-5) |
| Что будет считаться неуспехом? | **Гипотеза H-2:** Event Log insert добавляет > 50ms в createOrder. **Требует верификации на Этапе 0.** |

### TP-1: Integration Gateway

| Поле | Значение |
|---|---|
| Название | Integration / Partner Gateway |
| Какой бизнес-цели помогает? | Быстрее адаптироваться, снизить сложность интеграций |
| Где находится в AS-IS? | Монолит → INT_ORDER_EXPORT (.NET) + REST/очереди/batch для других партнёров |
| Что именно плохо работает? | Каждая интеграция — свой паттерн (DI-1). Нет единого контракта. Нет idempotency. |
| Что изменится в TO-BE? | Standalone Gateway читает события из Event Log. Partner adapters нормализуют протоколы. Idempotent delivery (event_id → PK). Retry + circuit breaker. |
| Что не меняется на этом этапе? | .NET Service для legacy партнёров на transition period. Core checkout. |
| Какие ограничения учитываются? | Нельзя breaking change для партнёров. Backward compatibility через dual-write. |
| Как проверяем результат? | ≥ 50% интеграций через Gateway (метрика C-2) |
| Что будет считаться неуспехом? | Gateway latency > 500ms p95, error rate > 0.1% |

### TP-4: Order Read Model (CQRS query side)

| Поле | Значение |
|---|---|
| Название | Order Read Model / Support UI |
| Какой бизнес-цели помогает? | Предсказуемая обработка, снижение ручных операций |
| Где находится в AS-IS? | Admin Tools → Oracle (прямой SQL). Поддержка видит данные напрямую из ORDERS/STATUS_LOG. |
| Что именно плохо работает? | Нет единой карточки заказа (SO-1). Расхождение статусов (SO-2). |
| Что изменится в TO-BE? | Read-optimized projection обновляется из событий. API для Admin Tools. Dual-layer status (customer + operator). |
| Что не меняется на этом этапе? | Write path монолита. Oracle OLTP. Payment session — синхронный вызов. |
| Какие ограничения учитываются? | Eventual consistency для read model допустима. Read-only — zero risk к write path. |
| Как проверяем результат? | Снижение MTTR на 30% (метрика C-1) |
| Что будет считаться неуспехом? | **Гипотеза H-1:** Read model staleness > 30 сек. **Требует верификации на Этапе 0.** |

### TP-2: Order State Service

| Поле | Значение |
|---|---|
| Название | Order State / Workflow Service |
| Какой бизнес-цели помогает? | Предсказуемая обработка заказов, снижение обращений в поддержку |
| Где находится в AS-IS? | Распределённая state machine: OrderProc, PaymentOrch, batch-процедуры пишут статусы по-разному (DT-4, SO-2). |
| Что именно плохо работает? | Клиент, письмо, оператор, склад — видят разные статусы (SO-2). Расхождение формального ЖЦ и фактического поведения (PZ-03). |
| Что изменится в TO-BE? | Явная state-machine с журналом переходов. Dual-layer status: customer-facing + operator-facing detailed view. |
| Что не меняется на этом этапе? | Oracle OLTP остаётся источником данных. |
| Какие ограничения учитываются? | Нельзя breaking change для внешних систем (маркетплейсы читают статусы). Eventual consistency допустима для Read Model. |
| Как проверяем результат? | 100% активных заказов в консистентном статусе (cutover-plan.md) |
| Что будет считаться неуспехом? | Расхождение new vs old > порога (TBD, GAP-04) |

### TP-5: Подготовка к отказу от Oracle

| Поле | Значение |
|---|---|
| Название | Подготовка к отказу от Oracle (abstraction layer) |
| Какой бизнес-цели помогает? | Постепенный уход от Oracle без остановки бизнеса (CON-09, BF-8) |
| Где находится в AS-IS? | Прямые SQL-вызовы из Java (LegacySqlExecutor), бизнес-логика в PL/SQL (DT-4). |
| Что именно плохо работает? | Oracle как SPOF (PZ-06). Бизнес-логика в stored procedures (DT-4). Зависимость от Oracle-специфики. |
| Что изменится в TO-BE? | Слой абстракции доступа к данным (repository pattern). Новые сервисы без Oracle-специфики. Inventory Oracle-зависимостей. |
| Что не меняется на этом этапе? | Oracle остаётся основным хранилищем. Миграция данных — отдельный Этап 4. |
| Какие ограничения учитываются? | On-prem, ресурсы близки к пределу. Нельзя добавлять Kafka/новый брокер. |
| Как проверяем результат? | Новые сервисы не имеют прямых SQL-зависимостей от Oracle. |
| Что будет считаться неуспехом? | Новые сервисы зависят от Oracle-специфики |

---

## 6.1. Паспорт каждой точки трансформации

### TP-3: Event Capture Layer

| Вопрос | Ответ |
|---|---|
| Какой бизнес-цели помогает? | Прозрачность данных, снижение MTTR |
| Где находится в AS-IS? | Java-монолит, createOrder метод |
| Что именно плохо работает сейчас? | Нет событий. 8 шагов в одном методе без publish |
| Что изменится в TO-BE? | OrderEventPublisher, EVENT_LOG table (append-only) |
| Что не меняется на этом этапе? | Бизнес-логика, Oracle OLTP, Payment session (синхронный вызов) |
| Какие ограничения учитываются? | On-prem, no Kafka, same DB transaction |
| Как проверяем результат? | Event history coverage ≥ 80%, latency delta < TBD (H-2, гипотеза) |
| Что будет считаться неуспехом? | **Гипотеза H-2:** Event Log insert > 50ms, data loss. **Требует верификации на Этапе 0.** |

### TP-1: Integration Gateway

| Вопрос | Ответ |
|---|---|
| Какой бизнес-цели помогает? | Быстрее адаптироваться, unified integrations |
| Где находится в AS-IS? | Staging tables, REST, batch, queues |
| Что именно плохо работает сейчас? | Каждый паттерн свой, нет idempotency, manual overrides |
| Что изменится в TO-BE? | Event consumer + partner adapters + circuit breaker |
| Что не меняется на этом этапе? | Legacy .NET Service на transition period |
| Какие ограничения учитываются? | Backward compatibility, dual-write |
| Как проверяем результат? | ≥ 50% партнёров через Gateway, error rate < 0.1% |
| Что будет считаться неуспехом? | Gateway latency > 500ms, partner onboarding не быстрее |

### TP-4: Order Read Model

| Вопрос | Ответ |
|---|---|
| Какой бизнес-цели помогает? | Предсказуемая обработка, единая карточка |
| Где находится в AS-IS? | Admin Tools → Oracle direct SQL |
| Что именно плохо работает сейчас? | Нет единого источника, разные статусы для ролей |
| Что изменится в TO-BE? | Read-optimized projection + API + dual-layer status |
| Что не меняется на этом этапе? | Write path монолита |
| Какие ограничения учитываются? | Eventual consistency, read-only |
| Как проверяем результат? | MTTR снижение на 30%, staleness < TBD (H-1, гипотеза) |
| Что будет считаться неуспехом? | **Гипотеза H-1:** Staleness > 30s, inconsistent data. **Требует верификации на Этапе 0.** |

### TP-2: Order State Service

| Вопрос | Ответ |
|---|---|
| Какой бизнес-цели помогает? | Предсказуемая обработка, снижение обращений в поддержку |
| Где находится в AS-IS? | Распределённая state machine (OrderProc, PaymentOrch, batch) |
| Что именно плохо работает сейчас? | Клиент, письмо, оператор — видят разные статусы (SO-2) |
| Что изменится в TO-BE? | Явная state-machine с журналом переходов, dual-layer status |
| Что не меняется на этом этапе? | Oracle OLTP остаётся источником данных |
| Какие ограничения учитываются? | Нельзя breaking change для внешних систем |
| Как проверяем результат? | 100% заказов в консистентном статусе (cutover-plan.md) |
| Что будет считаться неуспехом? | Расхождение new vs old > порога (TBD, GAP-04) |

### TP-5: Подготовка к отказу от Oracle

| Вопрос | Ответ |
|---|---|
| Какой бизнес-цели помогает? | Постепенный уход от Oracle без остановки бизнеса |
| Где находится в AS-IS? | Прямые SQL-вызовы, business logic в PL/SQL (DT-4) |
| Что именно плохо работает сейчас? | Oracle как SPOF (PZ-06), зависимость от Oracle-специфики |
| Что изменится в TO-BE? | Слой абстракции доступа к данным, inventory Oracle-зависимостей |
| Что не меняется на этом этапе? | Oracle остаётся основным хранилищем |
| Какие ограничения учитываются? | On-prem, no Kafka, incremental migration |
| Как проверяем результат? | Новые сервисы без прямых SQL-зависимостей от Oracle |
| Что будет считаться неуспехом? | Новые сервисы зависят от Oracle-специфики |

---

## 7. Матрица прослеживаемости изменений

| Препятствие AS-IS | Бизнес-эффект | Точка трансформации | Архитектурное решение | Метрика |
|---|---|---|---|---|
| P-1. 8 шагов createOrder, sync вызовы | Снижение длительности транзакций, предсказуемость | TP-3: Event Capture Layer | OrderEventPublisher + EVENT_LOG (same tx) | Event coverage ≥ 80%, latency delta < 50ms |
| P-2. Распределённая state machine | Единая карточка заказа, согласованные статусы | TP-2: Order State Service, TP-4: Order Read Model | State-machine + CQRS projection + dual-layer status | 100% заказов в консистентном статусе, MTTR -30% |
| P-3. Staging tables, нет единого контракта | Быстрый onboarding партнёров, меньше ручных операций | TP-1: Integration Gateway | Event consumer + partner adapters + CB | ≥ 50% через Gateway, error rate < 0.1% |
| P-4. Аналитика конкурирует с OLTP | Разгрузка Oracle, согласованные цифры | TP-4: Order Read Model | Read-optimized projection из событий | Без деградации checkout |
| P-5. Нет сквозной трассировки | Root-cause analysis за минуты | TP-3: Event Capture Layer | Event Log с correlation_id | Event coverage ≥ 80% |
| P-6. Зависимость от Oracle (PL/SQL, SPOF) | Возможность миграции на целевую СУБД | TP-5: Oracle migration prep | Repository pattern, inventory Oracle-зависимостей | Новые сервисы без Oracle-специфики |

---

## 8. Анализ связности

| Вид связности | Где проявляется | Последствие | Как ослабляем в TO-BE |
|---|---|---|---|
| **По данным** | Oracle: ORDERS, STATUS_LOG, INT_ORDER_EXPORT, PROC — всё на одном инстансе | SPOF, конкуренция OLTP/OLAP (PZ-06) | Event Log separate partition, Read Model разгружает Oracle |
| **По вызовам** | createOrder: sync payment + sync delivery в одной транзакции | Order row locked на 60+ сек при timeout | Event Log decouples, Gateway async |
| **По развёртыванию** | Все компоненты монолита — единый релиз | Нельзя выпускать independently (DT-5) | Strangler Fig: Gateway/Read Model — независимые |
| **По процессу** | Статусы: OrderProc, PaymentOrch, batch — все пишут в статус | Расхождения между контурами (SO-2) | Event-driven update Read Model |

---

## 9. Транзакционные границы

> **Важно:** в Wave 1-2 мы переключаем ТОЛЬКО чтение карточки поддержки (TP-4: Order Read Model). Запись статусов и checkout остаются на старом пути (монолит + Oracle). Поэтому транзакционные границы ниже описывают AS-IS (как есть сейчас), а TO-BE — что добавлено, но НЕ меняет write-path.

| Бизнес-операция | AS-IS граница | TO-BE (Wave 1-2) граница | Тип согласованности | Компенсация / обработка ошибок |
|---|---|---|---|---|
| CreateOrder (запись) | Одно DB tx: insert order + staging + sync delivery + sync payment (60+ сек). **НЕ МЕНЯЕМ в Wave 1-2.** | То же самое. ONLY добавлен insert event_log в same DB tx (через OrderEventPublisher). | Строгая для order; append-only для events | Gateway retry с CB; idempotent delivery. Payment session — синхронный вызов (см. ниже). |
| CreateOrder (чтение/отображение) | Admin Tools → Oracle (прямой SQL). Оператор видит разрозненные данные. | Admin Tools → Read Model API (CQRS projection из событий). **Это единственное переключение Wave 1.** | Eventual (staleness < TBD, см. гипотезу H-1) | Read Model staleness alert. При staleness > порог — fallback на Oracle direct SQL. |
| Status transition (запись) | Распределённое: OrderProc, PaymentOrch, batch-процедуры пишут статусы по-разному. **НЕ МЕНЯЕМ в Wave 1-2.** | То же самое. События статусов пишутся в Event Log, но write-path не меняется. | Eventual | TP-2 (Wave 2+): явная state-machine. |
| Status transition (чтение) | Клиент, письмо, оператор — видят разные статусы. | Двойной статус: customer-facing (из событий) + operator-facing (Read Model). | Eventual (staleness < TBD, см. гипотезу H-1) | Read Model staleness alert > 30 сек (H-1). |
| Payment session (синхронный вызов) | Monolith → sync payment create session (blocking). | **ОСТАЁТСЯ СИХРОННЫМ в Wave 1-2.** Payment Orchestration НЕ переписываем (зона ОПАСНО, раздел 10.3). | Строгая | Circuit breaker, timeout. |
| Delivery reservation | Monolith → sync delivery reserve (blocking) в createOrder. | **ОСТАЁТСЯ СИХРОННЫМ в Wave 1-2** для основного checkout path. async fallback через Gateway — TP-1 (Wave 2+). | Строгая (sync) → eventual (async fallback) | Gateway retry 5x, CB open → no-bid fallback. |
| Partner delivery sync | Monolith → INT_ORDER_EXPORT (.NET staging). | Event Log → Gateway → partner async. | eventual | Gateway retry 5x, CB open → no-bid fallback. |
| Analytics refresh | Python Jobs → direct Oracle SQL (concurrent with OLTP). | Python Jobs → Event Log events (decoupled). | eventual | Event ordering preserved; backpressure. |

### 9.1. Гипотезы порогов (требуют верификации на Этапе 0)

| Гипотеза | Значение | Где применяется | Кто согласует | Статус |
|---|---|---|---|---|
| H-1 | Read Model staleness ≤ 30 секунд | Поддержка (operator UI) | Tech lead + Руководитель поддержки | **Гипотеза** — замерить baseline на Этапе 0 |
| H-2 | Event Log insert overhead ≤ 50 мс на createOrder | Monolith Event Publisher | Tech lead | **Гипотеза** — нагрузочное тестирование на Этапе 0 |
| H-3 | % зависших заказов ≤ 0.1% | Cutover post-validation | Команда заказов + Поддержка | **Гипотеза** — определить на Этапе 0 |
| H-4 | Число ручных разборов ≤ X в день | Поддержка | Руководитель поддержки | **Гипотеза** — baseline на Этапе 0 |

---

## 10. Целевая архитектура первого этапа

### 10.1. Границы TO-BE

**Входит в целевое состояние (Wave 1-2):**
- OrderEventPublisher (в монолите, без изменения логики)
- Event Log table (append-only, partitioned)
- Integration Gateway (event consumer + adapters + CB)
- Order Read Model (CQRS projection + API)
- Dual-layer status (customer + operator views)

**Не входит в целевое состояние:**
- Core checkout (createOrder — НЕ переписываем)
- Payment Orchestration — остаётся в монолите (синхронный вызов)
- Pricing & Promo Logic — остаётся в монолите
- Delivery Routing — остаётся в монолите (синхронный вызов в checkout)
- Oracle migration — подготовка, не замена

### 10.1.1. Явный переход для 1-го пилота (Wave 1)

**Объект переключения:** только **чтение** карточки заказа для поддержки (TP-4: Order Read Model).

| Что | Текущий путь (AS-IS) | Новый путь (TO-BE) | Что не меняется |
|---|---|---|---|
| **Запись статуса** | Монолит → Oracle (OrderProc, PaymentOrch, batch) | То же самое | Write-path монолита НЕ меняется |
| **Checkout (createOrder)** | 8 sync шагов, sync payment + sync delivery | То же самое + Event Log insert | Payment session — синхронный вызов |
| **Чтение карточки заказа (поддержка)** | Admin Tools → Oracle direct SQL | Admin Tools → Read Model API (CQRS) | **→ Это единственное переключение Wave 1** |
| **Аналитика** | Python → Oracle direct SQL | Python → Event Log | Разгрузка OLTP от аналитики |

**Как монолит подхватит изменения после отката:**
- Read Model — read-only компонент. После отката Admin Tools возвращаются на direct SQL к Oracle (fallback прописан в разделе 9). Write-path монолита НЕ меняется ни на каком этапе Wave 1-2.
- **Необработанные события:** Gateway читает события из Event Log с offset-based cursor. При остановке Gateway — читает с последнего offset при перезапуске. Нет потери событий: Event Log — append-only, события хранятся до явного удаления (архивация на Этапе 1).

**Версия заказа для сверки:**
- Shadow-сверка идёт на **одной версии заказа**: один OrderID в Oracle → сравниваем статус в old path (Oracle ORDERS/STATUS_LOG) vs new path (Read Model projection). Это исключает проблему «快照 быстро устаревает» — сверка идёт в реальном времени, не по snapshot.

### 10.2. Компоненты TO-BE

| Компонент | Новый / существующий | Ответственность | Основные данные | Ключевые связи |
|---|---|---|---|---|
| OrderEventPublisher | Новый (in-monolith component) | Publish events at each createOrder step | OrderID, EventType, Payload, CorrelationID, Source | Monolith → Event Log |
| Event Log | Новый (Oracle table) | Append-only event store | EventID, AggregateID, EventType, Payload, CorrelationID, CreatedAt, Status | Monolith (write), Gateway (read), Python (read) |
| Integration Gateway | Новый (standalone service) | Event dispatch + partner adapters + resilience | EventID (idempotency), PartnerID, DeliveryStatus | Event Log (read), Marketplaces (REST), .NET (API) |
| Order Read Model | Новый (CQRS projection) | Read-optimized query side | Order projection, Status history, Dual-layer views | Event Log (read), Admin Tools (query) |
| Python Analytics Jobs | Изменяемый | Analytics from Event Log | Event projections, BI reports | Event Log (read), BI Reports |
| .NET Integration Service | Изменяемый | Partner integrations via Gateway | Export state, Delivery sync | Gateway API (read/write) |

### 10.3. Ключевые архитектурные решения

| № | Решение | Почему выбрано | Какие ограничения учитывает | Какие риски создаёт |
|---|---|---|---|---|
| 1 | Event Log в Oracle (не Kafka) | Low risk: не нужен новый компонент. Zero infrastructure change. Upgrade path в Wave 3 | On-prem, ресурсы близки к пределу. Нельзя добавлять Kafka | Oracle-зависимость усиливается. Ограничения throughput |
| 2 | OrderEventPublisher in-monolith (не standalone) | Publishing в same DB transaction: strong consistency. No new deploy target | Нельзя breaking change в core. Monolith — single deploy target | Publisher добавляет overhead к createOrder. **Гипотеза H-2** (≤ 50ms, требует верификации) |
| 3 | CQRS Read Model (не direct SQL to Oracle) | Decouples support from operational DB. Eventual consistency acceptable for read | Oracle уже under load. Analytics + OLTP compete | Staleness: eventual consistency. **Гипотеза H-1** (≤ 30 сек, требует верификации). Fallback на direct SQL при превышении |
| 4 | Integration Gateway (не enhanced .NET) | Unified pattern for all partners. Decouples monolith from external systems | Each partner integration adds branching | New component to operate. Migration period: dual-write |
| 5 | Strangler Fig (не greenfield rewrite) | Incremental, reversible. Business value at each step | Cannot stop business. Each step must deliver value | Duplicated logic during migration. Shadow comparison needed |
| 6 | **Wave 1: только чтение (Read-only pilot)** | Write-path НЕ переключается — zero risk к checkout. Read Model — consumer, не writer. | CON-01: нельзя останавливать бизнес. DT-8: «не трогать payment/order create» | Read Model eventual consistency — не подходит для write-сценариев |

---

### 10.3. Зоны, которые на первом этапе трогать ОПАСНО

Зоны, которые целенаправленно исключены из Wave 1-2, так как их изменение создаёт неприемлемый риск для бизнеса.

| Зона | Причина запрета | Риск изменения | Когда можно трогать |
|---|---|---|---|
| Core checkout (createOrder бизнес-логика) | Наивысший риск revenue loss (CON-01); 8 sync шагов в одном методе | Blocking order flow, потеря выручки | Wave 3+; после стабилизации Event Log и Read Model |
| Payment Orchestration | Прямое влияние на платежи и выручку; DT-8: «я бы не трогал payment» | Потеря платежей, каскадные сбои | Wave 3+; после тестирования на non-payment доменах |
| Pricing & Promo Logic | Сложная, фрагментированная логика (DT-2); high bus-factor | Ошибки ценообразования, финансовые потери | Wave 3+; после consolidation pricing в едином домене |
| Delivery Routing | Distributed rules across code, configs, Oracle (DI-2) | Ошибки маршрутизации, задержки доставки | Wave 3+; после стабилизации Integration Gateway |
| Oracle migration (полная замена) | 12+ месяцев работы, зависимость business logic в PL/SQL (DT-4) | Потеря данных, остановка бизнеса | Wave 4+; после abstraction layer (TP-5) и archiving (GAP-06) |

> **Принцип:** на Wave 1-2 трогать только append-only компоненты (Event Log, Gateway, Read Model), которые не модифицируют существующие данные в монолите.

---

## 11. Диаграмма TO-BE

*(см. to-be.puml — C4 Context Level)*

### Пояснение к диаграмме TO-BE

| Элемент | Что означает в кейсе | Почему важен для трансформации |
|---|---|---|
| Customer → Internet Shop | Стандартный checkout flow | Не меняем в Wave 1-2 |
| Operator → Read Model API | Поддержка с единой карточкой заказа | **Wave 1: единственное переключение.** Write-path НЕ меняется. Закрывает P-2 (расхождение статусов) |
| Monolith → Event Log (OLTP + События) | Event Publisher добавляет события в same DB tx | Закрывает P-1, P-5. Foundation для all downstream. Payment session — синхронно |
| Event Log → Gateway / Python | Event-driven decoupling | Закрывает P-3 (integrations) и P-4 (analytics). Offset-based reading (GATEWAY_OFFSETS) |
| Gateway → Marketplaces / Delivery / .NET | Unified integration pattern | Decouples monolith от внешних систем. async (Wave 2+) |
| Python → BI Reports | Analytics from events, not Oracle | Разгружает OLTP (P-4) |
| Monolith → Payment Providers | Синхронный вызов платёжной сессии | **НЕ МЕНЯЕМ в Wave 1-2** (зона ОПАСНО, раздел 10.3) |

---

## 12. Разрыв между AS-IS и TO-BE

| Область | AS-IS | TO-BE первого этапа | Что нужно изменить |
|---|---|---|---|
| **Процессы** | CreateOrder: 8 sync шагов в одном методе. Status transitions distributed across components. | CreateOrder: insert order + insert event (same tx). Status via events → Read Model update. | Добавить OrderEventPublisher в монолит. Не менять бизнес-логику. |
| **Данные** | Oracle: ORDERS + STATUS_LOG + INT_ORDER_EXPORT + PROC — всё на одном инстансе. Десятки ТБ. | Oracle: ORDERS (OLTP) + EVENT_LOG (append-only, partitioned). Read Model — separate projection. | Создать EVENT_LOG table. Create Read Model projection. Partition EVENT_LOG by month. |
| **Интеграции** | REST + очереди + staging tables + batch. Каждая интеграция — свой паттерн. | Event Log → Gateway → Partner Adapters. Idempotent delivery (event_id → PK). Retry + CB. | Создать Gateway service. Migrate .NET Service from staging to Gateway API. |
| **Состояния** | Distributed state machine: OrderProc, PaymentOrch, batch procedures write status. | Event-driven: OrderEventPublisher publishes status events. Read Model aggregates status. | Add status events to publisher. Create dual-layer status in Read Model. |
| **Компоненты** | Monolith + Oracle + Python + .NET + BI. All connected to Oracle. | Monolith + Oracle + EVENT_LOG + Gateway + Read Model + Python (modified) + .NET (modified) | Deploy Gateway. Deploy Read Model. Modify Python and .NET read paths. |
| **Наблюдаемость** | Correlation ID не везде. RTO/RPO/SLA не заданы. Root-cause занимает 3 команды. | Event Log с correlation_id. Gateway metrics. Read Model staleness monitoring. | Configure event_log.correlation_id. Add Gateway metrics. Add Read Model staleness alert. |
| **Эксплуатационная модель** | Поддержка компенсирует архитектуру (SO-3). Ручные операции по exception. | Единая карточка заказа в Read Model. Автоматическая маршрутизация исключений. | Train support on Read Model UI. Reduce manual status overrides. |

---

## 13. Приоритизация

| Приоритет | Изменение / точка трансформации | Обоснование приоритета | Зависимости | Риск откладывания |
|---|---|---|---|---|
| 1 | TP-3: Event Capture Layer | Foundation для all downstream consumers. No breaking change to core logic. Low risk. | — | Без событий невозможно проверить Gateway или Read Model |
| 2 | TP-1: Integration Gateway | Decouples monolith from external systems. Fastest ROI for partner onboarding. | TP-3 (нужны события) | Продолжение proliferation интеграционных паттернов |
| 3 | TP-4: Order Read Model | Highest business value for support efficiency. Zero risk to write path. | TP-3 (нужны события), TP-1 (нужен Gateway для .NET) | Постоянная деградация MTTR, ручные операции |
| 4 | TP-2: Order State Service | Address PZ-03 — distributed state machine. Cutover for status domain. | TP-3 (events), TP-4 (read model для UI) | Расхождение статусов, MTTR |
| 5 | TP-5: Oracle migration prep | Foundation for long-term Oracle migration (Wave 3-4). Inventory + abstraction. | — | Зависимость от Oracle, SPOF |

---

## 14. Риски и открытые вопросы

### Риски

| Риск | Где возникает | Вероятность | Влияние | Меры контроля | Условие остановки / эскалации |
|---|---|---|---|---|---|
| R1. Event Log insert добавляет latency в createOrder | Monolith → Oracle | Средняя | Среднее | Monitor latency delta. Async insert в same tx. | Latency delta > 50ms → Rollback publisher |
| R2. Gateway становится SPOF для интеграций | Gateway | Средняя | Высокое | Circuit breaker. Fallback на staging на transition period. | Gateway error rate > 1% → Disable routing |
| R3. Read Model staleness > 30 сек | Read Model | Низкая | Среднее | Staleness monitoring alert. Backpressure handling. | Staleness > 60s → Alert DBA + Support Lead |
| R4. Oracle performance деградирует из-за EVENT_LOG | Oracle | Среднее | Высокое | Partitioning by month. Archive old data. Monitor IOPS. | Oracle IOPS > 80% → Throttle event insert |

### Открытые вопросы

| Вопрос | Почему важно уточнить | Кто должен ответить | Срок ответа | Что нельзя делать без ответа |
|---|---|---|---|---|
| GAP-01: RTO / RPO | Определяет DR-стратегию и replication-модель | Бизнес-владелец + Эксплуатация | До Wave 3 | Невозможно обосновать DR-plan |
| GAP-02: SLA / SLO | Определяет пороги мониторинга и алертинга | Продажи / клиентский опыт | До Wave 2 | Невозможно настроить correct alerts |
| GAP-04: Консистентность статусов | Допустима eventual или нужна strong? | Команда заказов | До Wave 2 | Невозможно выбрать согласованность для Read Model |
| GAP-05: Правила деградации | Поведение при недоступности внешних систем | Платежи + Логистика | До Wave 2 | Невозможно настроить CB thresholds |
| GAP-06: Задержка репликации / архивации | Влияет на политика retention EVENT_LOG | Инфраструктура + Аналитика | До Wave 3 | Невозможно спроектировать archival policy |
| GAP-08: Требования импортозамещения | Когда и на что мигрировать Oracle | Руководство + Инфраструктура | До Wave 3 | Невозможно спроектировать data abstraction layer |
| GAP-07: SLA партнёрских интеграций | Определяет contract Gateway | Внешние партнёры | До Wave 2 | Невозможно настроить partner adapters |
