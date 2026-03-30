# ИДЗ-2. ClickHouse: колоночное хранилище, движки и OLAP-аналитика

## Цель

Развернуть ClickHouse на одном узле, спроектировать схему под аналитическую
нагрузку, выполнить те же бизнес-запросы что и в ИДЗ-1 (PostgreSQL)
и на практике сравнить подходы OLTP и OLAP.

## Условия

- ОС: Debian 12 / Ubuntu 22.04+ (допускается Docker).
- ClickHouse актуальной стабильной версии.
- **Те же данные**, что в ИДЗ-1 (интернет-магазин), но в денормализованном виде.
- Все результаты — текстовые файлы и SQL-скрипты. **Скриншоты запрещены.**

## Задание

### Часть 1. Установка и начальная настройка

1. Установить ClickHouse-server и ClickHouse-client.
2. Настроить `config.xml` / `config.d/`:
   - прослушивание на `0.0.0.0`;
   - отдельный профиль `readonly` с `readonly = 1`;
   - пользователь `analyst` с профилем `readonly`.
3. Проверить подключение от обоих пользователей (`default`, `analyst`).

### Часть 2. Проектирование схемы — плоская денормализованная таблица

В отличие от PostgreSQL (3NF), в ClickHouse данные хранятся **денормализованно**.
Объяснить в README, почему:
- нет JOIN-ов на лету (дорого в колоночном хранилище);
- избыточность данных компенсируется сжатием;
- `LowCardinality` заменяет справочные таблицы.

Создать **три таблицы** на разных движках:

| Таблица | Движок | Назначение |
|---|---|---|
| `orders_flat` | `MergeTree` | Основное хранилище. Одна строка = одна позиция заказа. `ORDER BY (category, toStartOfHour(order_date), status)` |
| `orders_ttl` | `MergeTree` с TTL | То же, но данные старше 90 дней перемещаются на «холодный» диск или удаляются |
| `monthly_sales` | `SummingMergeTree` | Агрегат: выручка и количество за месяц по категории и региону |

Поля `orders_flat`:

```sql
CREATE TABLE orders_flat (
    order_date       Date,
    order_datetime   DateTime,
    order_id         UInt64,
    customer_id      UInt64,
    customer_name    String,
    customer_email   LowCardinality(String),
    region           LowCardinality(String),
    product_id       UInt64,
    product_name     String,
    category         LowCardinality(String),
    quantity         UInt32,
    price            Decimal(12,2),
    line_total       Decimal(12,2),
    order_status     LowCardinality(String)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (category, toStartOfHour(order_datetime), order_status);
```

### Часть 3. Загрузка данных

Загрузить **те же данные** из ИДЗ-1, но в плоском виде.

Варианты:
- Экспорт из PostgreSQL в CSV (`COPY ... TO`), импорт в ClickHouse.
- Скрипт-трансформер, который JOIN-ит таблицы PG и пишет в CH.
- `INSERT ... SELECT` с `generateRandom()` для дополнения до **>= 1 000 000 строк**.

Скрипт загрузки / генерации должен быть в репозитории.

### Часть 4. Те же бизнес-запросы, другой движок

Выполнить **аналогичные** запросы из ИДЗ-1, но на ClickHouse:

1. **Топ-10 товаров** по выручке.
2. **Ежемесячная динамика продаж** по категориям.
3. **Процентиль p95/p99** стоимости заказа.
4. **Поиск клиента** по подстроке email.
5. **Сравнение** результата из `orders_flat` и `monthly_sales` (`SummingMergeTree`) —
   показать, что агрегаты предвычислены.

Для каждого запроса сохранить:
- SQL-запрос;
- результат;
- время выполнения.

### Часть 5. Демонстрация TTL

1. Вставить строки со старой датой (> 90 дней назад) в `orders_ttl`.
2. Выполнить `OPTIMIZE TABLE orders_ttl FINAL`.
3. Показать, что строки удалены / перемещены.
4. Сохранить вывод `system.parts` до и после.

### Часть 6. Системные таблицы и сжатие

```sql
-- Размер данных и степень сжатия
SELECT
    column,
    formatReadableSize(sum(column_data_compressed_bytes)) AS compressed,
    formatReadableSize(sum(column_data_uncompressed_bytes)) AS uncompressed,
    round(sum(column_data_uncompressed_bytes) / sum(column_data_compressed_bytes), 2) AS ratio
FROM system.parts_columns
WHERE table = 'orders_flat' AND active
GROUP BY column
ORDER BY sum(column_data_uncompressed_bytes) DESC;
```

Объяснить в README:
- какие колонки сжимаются лучше всего и почему;
- как `LowCardinality` влияет на сжатие;
- почему `ORDER BY` влияет на степень сжатия.

### Часть 7. Сравнение с PostgreSQL

Заполнить в README сравнительную таблицу **на основе реального опыта** из ИДЗ-1 и ИДЗ-2:

| Запрос / Операция | PostgreSQL (3NF) | ClickHouse (flat) | Вывод |
|-------------------|------------------|--------------------|-------|
| Вставка 1 строки | ... мс | ... мс | ... |
| Топ-10 товаров (1M строк) | ... мс | ... мс | ... |
| JOIN 4 таблиц | ... мс | не нужен | ... |
| Обновление статуса | ... мс | не поддерживается нативно | ... |
| Размер на диске (1M строк) | ... MB | ... MB | ... |
| Поиск по подстроке | ... | ... | ... |

## Структура репозитория

```
idz2/
├── README.md              # обоснование схемы, сравнение PG vs CH, сжатие
├── sql/
│   ├── 01_create_db.sql
│   ├── 02_orders_flat.sql
│   ├── 03_orders_ttl.sql
│   ├── 04_monthly_sales.sql
│   ├── 05_queries.sql
│   └── 06_system_tables.sql
├── scripts/
│   ├── generate_data.{py,sh}
│   └── pg_to_ch.{py,sh}      # опционально: трансфер из PG
├── config/
│   ├── users.xml
│   └── config.d/
│       └── listen.xml
└── checks/
    ├── top10_products.txt
    ├── monthly_sales.txt
    ├── p99_order_value.txt
    ├── summing_vs_raw.txt
    ├── ttl_demo.txt
    ├── compression_stats.txt
    └── pg_vs_ch_comparison.txt
```

## Требования к коммитам

Коммиты должны быть **атомарными и осмысленными**.

Плохо:
```
git add .
git commit -m "clickhouse"
```

Хорошо:
```
git commit -m "feat(idz2): add orders_flat MergeTree with LowCardinality"
git commit -m "feat(idz2): load 1M rows from PG export"
git commit -m "feat(idz2): add analytical queries and check results"
git commit -m "docs(idz2): add PG vs CH comparison table with benchmarks"
```

## Критерии оценки

| Вес | Критерий |
|-----|----------|
| **15%** | Установка и настройка ClickHouse (профили, пользователи) |
| **20%** | DDL трёх таблиц, обоснование денормализации и ORDER BY |
| **10%** | Загрузка данных (>= 1M строк, воспроизводимый скрипт) |
| **20%** | Аналитические запросы — корректность, результаты в checks/ |
| **10%** | TTL-демонстрация с system.parts |
| **10%** | Сжатие — анализ по колонкам, объяснение LowCardinality и ORDER BY |
| **10%** | Сравнительная таблица PG vs CH — заполнена реальными цифрами |
| **5%**  | Структура репозитория, README, качество коммитов |

## Бонусы (не обязательно)

- Materialized View поверх `orders_flat`, автоматически пишущий в `monthly_sales`.
- Сравнение кодеков (`CODEC(ZSTD)`, `CODEC(LZ4)`, `CODEC(Delta, ZSTD)`) на числовых колонках.
- `docker-compose.yml` с PostgreSQL и ClickHouse для side-by-side запуска.
- Использование `clickhouse-local` для трансформации CSV без сервера.
