# ИДЗ-1. PostgreSQL: структуры данных, нормализация и денормализация

## Цель

Спроектировать реляционную базу данных в PostgreSQL, пройти путь от
ненормализованной «плоской» таблицы до 3NF, затем осознанно денормализовать
под конкретный сценарий чтения. Понять, когда нормализация помогает,
а когда мешает.

## Условия

- PostgreSQL 15+ (допускается Docker).
- Все результаты — `.sql`-скрипты и текстовые файлы. **Скриншоты запрещены.**
- Предметная область — **интернет-магазин**: заказы, товары, клиенты, категории.

## Задание

### Часть 1. Ненормализованная таблица (UNF)

Создать одну «плоскую» таблицу `orders_raw`, имитирующую выгрузку из Excel:

```sql
CREATE TABLE orders_raw (
    order_id        INTEGER,
    order_date      DATE,
    customer_name   TEXT,          -- "Иванов Иван Иванович"
    customer_email  TEXT,
    customer_phone  TEXT,
    delivery_address TEXT,
    product_names   TEXT,          -- "Ноутбук, Мышь, Коврик"
    product_prices  TEXT,          -- "85000, 1500, 500"
    product_quantities TEXT,       -- "1, 1, 2"
    total_amount    NUMERIC,
    status          TEXT           -- "delivered"
);
```

Наполнить **>= 1000 строк** (скрипт генерации в репозитории).

Описать в README аномалии:
- аномалия вставки;
- аномалия обновления;
- аномалия удаления.

Привести **конкретный пример** каждой аномалии на данных из `orders_raw`.

### Часть 2. Нормализация до 3NF

Последовательно привести схему к нормальным формам.

#### 1NF — атомарность

- Разбить составные поля (`product_names`, `product_prices`, `product_quantities`)
  на отдельные строки.
- Убрать повторяющиеся группы.
- DDL + миграция данных из `orders_raw`.

#### 2NF — устранение частичных зависимостей

- Выделить сущности: `customers`, `orders`, `order_items`, `products`.
- Показать, какие зависимости были частичными и как они устранены.

#### 3NF — устранение транзитивных зависимостей

- Выделить `categories` (если товар имеет категорию),
  `addresses` (если адрес повторяется).
- Итоговая ER-диаграмма в PlantUML (`schema.puml`).

Итоговая схема (минимум):

```
customers (customer_id PK, name, email, phone)
addresses (address_id PK, customer_id FK, address)
categories (category_id PK, name)
products (product_id PK, name, category_id FK, price)
orders (order_id PK, customer_id FK, address_id FK, order_date, status, total_amount)
order_items (order_id FK, product_id FK, quantity, price_at_order)
```

Для каждого перехода (UNF→1NF→2NF→3NF) — отдельный SQL-файл с миграцией.

### Часть 3. OLTP-нагрузка на нормализованной схеме

Написать и выполнить типичные OLTP-запросы:

1. **Создание заказа** — транзакция с `INSERT` в `orders` + `order_items`,
   с проверкой наличия товара (использовать `SELECT ... FOR UPDATE`).
2. **Обновление статуса** — `UPDATE orders SET status = 'shipped'`.
3. **Получение заказа** — `SELECT` с `JOIN` по 4 таблицам
   (order + customer + items + products).
4. **Отчёт «топ-10 товаров»** — `GROUP BY` + `ORDER BY` + `LIMIT`.
5. **Поиск клиента** — по email (с индексом) и по подстроке имени (`LIKE` / `ILIKE`).

Для каждого запроса сохранить:
- сам запрос;
- `EXPLAIN ANALYZE` вывод;
- время выполнения.

### Часть 4. Денормализация

Показать **два приёма** денормализации и обосновать каждый:

#### 4.1. Материализованное представление для отчётов

```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT
    date_trunc('month', o.order_date) AS month,
    p.name AS product_name,
    c.name AS category_name,
    SUM(oi.quantity) AS total_qty,
    SUM(oi.quantity * oi.price_at_order) AS total_revenue
FROM order_items oi
JOIN orders o ON o.order_id = oi.order_id
JOIN products p ON p.product_id = oi.product_id
JOIN categories c ON c.category_id = p.category_id
GROUP BY 1, 2, 3;
```

Сравнить `EXPLAIN ANALYZE` запроса к MV vs запроса к нормализованным таблицам.

#### 4.2. Денормализация в таблицу

Добавить избыточное поле (например, `orders.customer_name` или
`order_items.product_name`) и описать:
- зачем (ускорение чтения, исторический снимок);
- какой ценой (аномалии обновления, триггер/код для синхронизации);
- когда это оправдано, а когда нет.

### Часть 5. Индексы

1. Создать индексы для запросов из Части 3.
2. Показать разницу в `EXPLAIN ANALYZE` **до** и **после** создания индекса.
3. Продемонстрировать, когда индекс **не помогает** (например, `LIKE '%text%'`
   без `pg_trgm`).
4. Создать GIN-индекс с `pg_trgm` для полнотекстового поиска по имени
   и показать разницу.

### Часть 6. Сравнительная таблица OLTP vs OLAP

В README заполнить таблицу (на основе опыта из этого ИДЗ и знаний о ClickHouse):

| Характеристика | OLTP (PostgreSQL) | OLAP (ClickHouse) |
|----------------|-------------------|--------------------|
| Модель хранения | строковая | колоночная |
| Типичный запрос | ... | ... |
| Нормализация | ... | ... |
| Транзакции | ... | ... |
| Вставка | ... | ... |
| Обновление/удаление | ... | ... |
| Масштабирование | ... | ... |
| Типичный use case | ... | ... |

Студент заполняет **самостоятельно** на основе практики и документации.

## Структура репозитория

```
idz1/
├── README.md                  # аномалии, обоснования, таблица OLTP vs OLAP
├── schema.puml                # ER-диаграмма итоговой 3NF-схемы
├── sql/
│   ├── 00_orders_raw.sql      # UNF: создание + INSERT тестовых данных
│   ├── 01_to_1nf.sql          # миграция в 1NF
│   ├── 02_to_2nf.sql          # миграция в 2NF
│   ├── 03_to_3nf.sql          # миграция в 3NF
│   ├── 04_oltp_queries.sql    # OLTP-запросы
│   ├── 05_indexes.sql         # создание индексов
│   ├── 06_denorm_mv.sql       # материализованное представление
│   └── 07_denorm_table.sql    # денормализация в таблицу
├── scripts/
│   └── generate_data.{py,sh}  # генерация тестовых данных
└── checks/
    ├── anomalies.txt           # примеры аномалий на данных
    ├── explain_before_idx.txt  # EXPLAIN до индексов
    ├── explain_after_idx.txt   # EXPLAIN после индексов
    ├── mv_vs_join.txt          # сравнение MV и JOIN
    └── trgm_demo.txt           # pg_trgm индекс
```

## Требования к коммитам

Коммиты должны быть **атомарными и осмысленными**.

Плохо:
```
git add .
git commit -m "my work"
```

Хорошо:
```
git commit -m "feat(idz1): add UNF table with test data"
git commit -m "feat(idz1): normalize to 1NF — split composite fields"
git commit -m "feat(idz1): normalize to 2NF — extract customers, products"
git commit -m "feat(idz1): normalize to 3NF — extract categories, addresses"
git commit -m "feat(idz1): add OLTP queries with EXPLAIN ANALYZE"
git commit -m "feat(idz1): add denormalization examples and comparison"
```

## Критерии оценки

| Вес | Критерий |
|-----|----------|
| **10%** | UNF-таблица, генерация данных, описание аномалий с примерами |
| **25%** | Нормализация UNF→1NF→2NF→3NF — корректность, DDL, миграции данных |
| **5%**  | ER-диаграмма в PlantUML |
| **20%** | OLTP-запросы — транзакция, JOIN, отчёт, EXPLAIN ANALYZE |
| **15%** | Денормализация — MV + избыточное поле, обоснование, сравнение EXPLAIN |
| **15%** | Индексы — B-tree, GIN/pg_trgm, сравнение до/после |
| **5%**  | Таблица OLTP vs OLAP — заполнена осмысленно |
| **5%**  | Структура репозитория, README, качество коммитов |

## Бонусы (не обязательно)

- `docker-compose.yml` с PostgreSQL и pgAdmin.
- BCNF/4NF — описать, выходит ли схема за рамки 3NF и почему.
- Partial index для фильтрации по `status = 'active'`.
- Использование `RETURNING` и CTE в транзакции создания заказа.
- Сравнение `jsonb`-поля vs отдельной таблицы для хранения атрибутов товара.
