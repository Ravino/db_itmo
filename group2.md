# Групповая работа 2. Multi-DB Pipeline: PostgreSQL + ClickHouse + ManticoreSearch

## Цель

Командой из 3-4 человек построить конвейер, в котором данные из OLTP-системы
(PostgreSQL) попадают в OLAP-хранилище (ClickHouse) для аналитики
и в поисковый движок (ManticoreSearch) для полнотекстового поиска.
Каждая система решает свою задачу — вместе они формируют типовую
архитектуру современного data-driven приложения.

## Топология

```
                    ┌──────────────────┐
                    │   PostgreSQL      │
                    │   (OLTP, master)  │
                    └────────┬─────────┘
                             │
                     CDC / ETL скрипт
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
   ┌──────────────┐  ┌────────────┐  ┌──────────────┐
   │  ClickHouse   │  │  Manticore  │  │  PostgreSQL   │
   │  (OLAP, 2x2)  │  │  Search     │  │  (read replica│
   │  + Keeper x3   │  │  (FT search)│  │   опционально)│
   └──────┬───────┘  └─────┬──────┘  └──────────────┘
          │                │
          ▼                ▼
   ┌──────────────────────────┐
   │       Grafana             │
   │  (аналитика + мониторинг) │
   └──────────────────────────┘
```

## Предметная область

**E-commerce платформа**: заказы, товары, клиенты, отзывы.

Эта же область используется в ИДЗ-1 (PostgreSQL), что даёт преемственность.

## Задание

### Часть 1. PostgreSQL — OLTP-ядро

1. Развернуть PostgreSQL с нормализованной схемой (3NF):
   - `customers`, `products`, `categories`, `orders`, `order_items`, `reviews`.
2. Таблица `reviews` — тексты отзывов (для поиска в ManticoreSearch):
   ```sql
   CREATE TABLE reviews (
       review_id   SERIAL PRIMARY KEY,
       product_id  INTEGER REFERENCES products(product_id),
       customer_id INTEGER REFERENCES customers(customer_id),
       rating      SMALLINT CHECK (rating BETWEEN 1 AND 5),
       title       TEXT NOT NULL,
       body        TEXT NOT NULL,
       created_at  TIMESTAMPTZ DEFAULT now()
   );
   ```
3. Наполнить данными: **>= 500 000 заказов**, **>= 200 000 отзывов**.
4. Показать типичные OLTP-операции: создание заказа (транзакция),
   обновление статуса, чтение заказа с JOIN-ами.

### Часть 2. ETL / CDC в ClickHouse

Перенести данные из PostgreSQL в ClickHouse для аналитики.

**Вариант A — ETL-скрипт** (проще):
- Python/Go-скрипт, который:
  - читает из PG (через `COPY TO` или `SELECT`);
  - трансформирует в плоскую денормализованную таблицу;
  - пишет в ClickHouse.
- Запускается по расписанию (cron / Makefile).

**Вариант B — CDC через Debezium/Kafka** (сложнее, даёт бонус):
- PostgreSQL с `wal_level = logical`;
- Debezium читает WAL и пишет в Kafka;
- ClickHouse Kafka-движок читает из Kafka.

В ClickHouse:
1. Кластер **2 шарда x 2 реплики** + 3 Keeper.
2. Денормализованная таблица `orders_analytics`:
   ```sql
   CREATE TABLE orders_analytics_local ON CLUSTER 'cluster_2x2' (
       order_date      Date,
       order_id        UInt64,
       customer_name   String,
       region          LowCardinality(String),
       product_name    String,
       category        LowCardinality(String),
       quantity        UInt32,
       price           Decimal(12,2),
       line_total      Decimal(12,2),
       order_status    LowCardinality(String)
   ) ENGINE = ReplicatedMergeTree(...)
   PARTITION BY toYYYYMM(order_date)
   ORDER BY (category, order_date);
   ```
3. `Distributed`-таблица поверх.
4. Агрегирующие MV: выручка по категориям, ежедневная динамика заказов.

### Часть 3. ManticoreSearch — поиск по отзывам

1. Развернуть ManticoreSearch.
2. Создать RT-индекс `reviews`:
   ```sql
   CREATE TABLE reviews (
       title       text,
       body        text,
       product_id  integer,
       customer_id integer,
       rating      integer,
       created_at  timestamp
   ) morphology='stem_enru' min_word_len='2';
   ```
3. ETL-скрипт: выгрузить отзывы из PostgreSQL → загрузить в ManticoreSearch.
4. Реализовать поисковые запросы:
   - полнотекстовый поиск по отзывам: `MATCH('отличный товар рекомендую')`;
   - фильтрация: `rating >= 4 AND product_id = 42`;
   - фасетный поиск: `FACET rating ORDER BY COUNT(*) DESC`;
   - поиск негативных отзывов: `MATCH('брак сломался возврат')`.

### Часть 4. Единая точка входа (API или скрипт)

Создать **демо-скрипт** (Python / Bash), который показывает сценарий работы системы:

```
1. Создать заказ в PostgreSQL (OLTP)
2. Запустить ETL → данные появляются в ClickHouse
3. Выполнить аналитический запрос в ClickHouse (OLAP)
   "Топ-5 категорий по выручке за последний месяц"
4. Добавить отзыв в PostgreSQL
5. Синхронизировать → отзыв появляется в ManticoreSearch
6. Выполнить полнотекстовый поиск в ManticoreSearch
   "Найти отзывы про 'качество сборки'"
```

Скрипт демонстрирует, что каждая БД решает свою задачу.

### Часть 5. Мониторинг (Grafana)

Дашборд с панелями:
- **PostgreSQL**: активные подключения, транзакции/сек, размер таблиц.
- **ClickHouse**: строки в таблицах, запросы/сек, статус репликации.
- **ManticoreSearch**: количество документов, время поиска.
- **Pipeline**: время последней синхронизации, количество обработанных записей.

Дашборд в JSON, provisioning через конфиг.

### Часть 6. Сравнительный анализ

В README — финальная таблица, заполненная **реальными данными** из проекта:

| Операция | PostgreSQL | ClickHouse | ManticoreSearch |
|----------|------------|------------|-----------------|
| Вставка 1 записи | ... мс | ... мс | ... мс |
| Вставка 100K записей | ... сек | ... сек | ... сек |
| SELECT по PK | ... мс | ... мс | ... мс |
| Аналитика (GROUP BY, 1M строк) | ... мс | ... мс | N/A |
| Полнотекстовый поиск (200K docs) | ... мс | N/A | ... мс |
| UPDATE 1 записи | ... мс | не рекомендуется | ... мс |
| Размер на диске | ... MB | ... MB | ... MB |

Выводы: какую систему для чего использовать и почему.

## Распределение работы в команде

| Роль | Зона ответственности |
|------|----------------------|
| **OLTP** | PostgreSQL: схема, данные, транзакции, отзывы |
| **OLAP** | ClickHouse: кластер 2x2, денормализация, MV, аналитика |
| **Search** | ManticoreSearch: индекс, поиск, фасеты |
| **Pipeline** | ETL-скрипты, синхронизация, демо-сценарий, Grafana |

Распределение фиксируется в README. Git log должен подтверждать.

## Структура репозитория

```
group2/
├── README.md                   # архитектура, сравнение, выводы
├── Makefile                    # up, down, etl, demo, test
├── docker-compose.yml
├── .env.example
├── config/
│   ├── postgresql/
│   │   └── postgresql.conf
│   ├── clickhouse/
│   │   ├── cluster.xml
│   │   └── macros/
│   ├── keeper/
│   ├── manticore/
│   │   └── manticore.conf
│   └── prometheus/
│       └── prometheus.yml
├── sql/
│   ├── pg/
│   │   ├── 01_schema.sql
│   │   ├── 02_seed_data.sql
│   │   └── 03_oltp_queries.sql
│   ├── ch/
│   │   ├── 01_tables.sql
│   │   ├── 02_mv.sql
│   │   └── 03_analytics.sql
│   └── manticore/
│       ├── 01_create_index.sql
│       └── 02_search_queries.sql
├── etl/
│   ├── pg_to_ch.py             # PostgreSQL → ClickHouse
│   ├── pg_to_manticore.py      # PostgreSQL → ManticoreSearch
│   └── requirements.txt
├── scripts/
│   ├── generate_data.py
│   └── demo_scenario.py        # end-to-end демо
├── monitoring/
│   ├── dashboards/
│   │   └── multi_db.json
│   └── provisioning/
└── checks/
    ├── pg_oltp.txt
    ├── ch_analytics.txt
    ├── manticore_search.txt
    ├── etl_sync.txt
    ├── comparison_table.txt
    └── demo_output.txt
```

## Требования к коммитам

- Каждый участник коммитит **из-под своего имени**.
- Атомарные, осмысленные коммиты.
- Рекомендуется работа через ветки + PR.

Плохо:
```
git add .
git commit -m "project"
```

Хорошо:
```
git commit -m "feat(pg): add 3NF schema with reviews table"
git commit -m "feat(ch): add 2x2 cluster with analytics tables"
git commit -m "feat(manticore): add RT-index for product reviews"
git commit -m "feat(etl): add PG→CH sync script with incremental load"
git commit -m "feat(demo): add end-to-end scenario script"
```

## Критерии оценки

| Вес | Критерий |
|-----|----------|
| **15%** | PostgreSQL — нормализованная схема, данные, OLTP-операции |
| **15%** | ClickHouse — кластер 2x2, денормализация, аналитические запросы |
| **15%** | ManticoreSearch — RT-индекс, полнотекстовый + фасетный поиск |
| **20%** | ETL/Pipeline — синхронизация PG→CH и PG→Manticore, воспроизводимость |
| **10%** | Демо-сценарий — end-to-end поток работает |
| **10%** | Сравнительный анализ — таблица с реальными замерами, выводы |
| **10%** | Мониторинг — Grafana-дашборд, provisioning |
| **5%**  | Командная работа — README, структура, git log от разных участников |

## Бонусы (не обязательно)

- CDC через Debezium + Kafka вместо batch ETL.
- REST API (FastAPI / Go) перед тремя базами — роутинг запросов по типу.
- Репликация PostgreSQL (primary + read replica).
- Кластер ManticoreSearch с репликацией.
- CI pipeline с `make test`.
- PlantUML-диаграмма архитектуры (`architecture.puml`).
