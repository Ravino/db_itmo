# ИДЗ-5. ManticoreSearch: полнотекстовый поиск и NoSQL-подход

## Цель

Развернуть ManticoreSearch, разобраться с полнотекстовым поиском, RT-индексами,
фасетным поиском и сравнить подход «поисковый движок» с реляционным (PostgreSQL)
и колоночным (ClickHouse) хранилищами на задаче поиска.

## Зачем ManticoreSearch

ManticoreSearch — форк Sphinx, написанный на C++, с фокусом на:
- полнотекстовый поиск (BM25, морфология, стемминг);
- real-time индексы (вставка без полной переиндексации);
- SQL-совместимый интерфейс;
- JSON-атрибуты (NoSQL-элемент);
- фасетный поиск и агрегации.

Это не замена PostgreSQL или ClickHouse, а **дополнение** для задач поиска.

## Условия

- ManticoreSearch актуальной стабильной версии (допускается Docker).
- Данные: **каталог товаров** (>= 100 000 записей) с текстовыми описаниями.
- Все результаты — текстовые файлы. **Скриншоты запрещены.**

## Задание

### Часть 1. Установка и настройка

1. Развернуть ManticoreSearch (Docker или пакет).
2. Подключиться через MySQL-протокол:
   ```bash
   mysql -h 127.0.0.1 -P 9306
   ```
3. Подключиться через HTTP API:
   ```bash
   curl -s http://localhost:9308/sql -d "query=SHOW TABLES"
   ```
4. Сохранить вывод обоих подключений в `checks/connectivity.txt`.

### Часть 2. Создание RT-индекса

Создать real-time индекс для каталога товаров:

```sql
CREATE TABLE products (
    title         text,
    description   text,
    category      string,
    brand         string,
    price         float,
    rating        float,
    reviews_count integer,
    in_stock      bool,
    tags          json,
    created_at    timestamp
) morphology='stem_enru' min_word_len='2' html_strip='1';
```

Объяснить в README:
- что делает `morphology='stem_enru'` (стемминг для русского и английского);
- зачем `min_word_len` и `html_strip`;
- чем RT-индекс отличается от plain-индекса.

### Часть 3. Загрузка данных

1. Подготовить набор данных: **>= 100 000 товаров** с текстовыми описаниями.
   Допустимые источники:
   - Генератор на Python (faker / собственный);
   - Открытые датасеты (Amazon products, etc.) — указать источник.
2. Загрузить через `INSERT` (SQL) или `/bulk` (HTTP API).
3. Показать количество загруженных записей:
   ```sql
   SELECT COUNT(*) FROM products;
   ```
4. Скрипт загрузки должен быть в репозитории.

### Часть 4. Полнотекстовый поиск

Выполнить и сохранить результаты:

#### 4.1. Базовый поиск

```sql
SELECT id, title, WEIGHT() AS w
FROM products
WHERE MATCH('wireless bluetooth headphones')
ORDER BY w DESC
LIMIT 10;
```

#### 4.2. Поиск с точной фразой

```sql
SELECT id, title, WEIGHT() AS w
FROM products
WHERE MATCH('"noise cancelling"')
LIMIT 10;
```

#### 4.3. Поиск с оператором proximity

```sql
SELECT id, title, WEIGHT() AS w
FROM products
WHERE MATCH('"portable speaker"~3')
LIMIT 10;
```

#### 4.4. Поиск с фильтрацией по атрибутам

```sql
SELECT id, title, price, rating
FROM products
WHERE MATCH('laptop') AND price BETWEEN 30000 AND 80000 AND rating >= 4.0
ORDER BY rating DESC
LIMIT 10;
```

#### 4.5. Поиск по JSON-атрибуту

```sql
SELECT id, title, tags
FROM products
WHERE MATCH('phone') AND tags.color = 'black'
LIMIT 10;
```

Для каждого запроса сохранить: запрос, результат, время выполнения.

### Часть 5. Фасетный поиск и агрегации

```sql
SELECT category, COUNT(*) AS cnt, AVG(price) AS avg_price
FROM products
WHERE MATCH('gaming')
GROUP BY category
ORDER BY cnt DESC;
```

Также выполнить `FACET`:

```sql
SELECT id, title, price FROM products WHERE MATCH('gaming')
FACET category ORDER BY COUNT(*) DESC
FACET brand ORDER BY COUNT(*) DESC;
```

Объяснить в README, зачем фасетный поиск в e-commerce (фильтры каталога).

### Часть 6. Сравнение с PostgreSQL

На тех же данных (или подмножестве) выполнить полнотекстовый поиск в PostgreSQL:

```sql
-- PostgreSQL: tsvector + GIN
ALTER TABLE pg_products ADD COLUMN tsv tsvector
    GENERATED ALWAYS AS (to_tsvector('english', title || ' ' || description)) STORED;
CREATE INDEX idx_tsv ON pg_products USING GIN(tsv);

SELECT title, ts_rank(tsv, q) AS rank
FROM pg_products, to_tsquery('english', 'wireless & bluetooth & headphones') q
WHERE tsv @@ q
ORDER BY rank DESC
LIMIT 10;
```

Заполнить в README сравнительную таблицу:

| Характеристика | ManticoreSearch | PostgreSQL (tsvector) |
|----------------|-----------------|------------------------|
| Время поиска (100K docs) | ... мс | ... мс |
| Релевантность (BM25 vs ts_rank) | ... | ... |
| Морфология из коробки | ... | ... |
| Фасетный поиск | ... | ... |
| JSON-атрибуты | ... | ... |
| Транзакции | нет | да |
| Когда использовать | ... | ... |

### Часть 7. Обновление и удаление (NoSQL-аспект)

Продемонстрировать:

1. **UPDATE** — обновить цену или рейтинг записи, показать результат.
2. **DELETE** — удалить запись, показать что поиск её больше не находит.
3. **REPLACE** — заменить документ целиком.
4. Объяснить в README, чем UPDATE в ManticoreSearch отличается от UPDATE в PostgreSQL
   (нет транзакций, eventual consistency в кластере).

## Структура репозитория

```
idz5/
├── README.md                  # морфология, сравнение, фасеты, NoSQL vs SQL
├── docker-compose.yml         # или manticore.conf
├── config/
│   └── manticore.conf         # если без Docker
├── sql/
│   ├── 01_create_index.sql
│   ├── 02_search_queries.sql
│   ├── 03_facets.sql
│   ├── 04_update_delete.sql
│   └── 05_pg_comparison.sql   # запросы к PostgreSQL для сравнения
├── scripts/
│   └── load_products.{py,sh}  # генерация + загрузка
└── checks/
    ├── connectivity.txt
    ├── basic_search.txt
    ├── phrase_search.txt
    ├── proximity_search.txt
    ├── filtered_search.txt
    ├── json_search.txt
    ├── facets.txt
    ├── update_delete.txt
    └── pg_vs_manticore.txt
```

## Требования к коммитам

Коммиты должны быть **атомарными и осмысленными**.

Плохо:
```
git add .
git commit -m "manticore"
```

Хорошо:
```
git commit -m "feat(idz5): add docker-compose with ManticoreSearch"
git commit -m "feat(idz5): create RT-index for product catalog"
git commit -m "feat(idz5): add product data loader (100K items)"
git commit -m "feat(idz5): add full-text search queries"
git commit -m "feat(idz5): add faceted search examples"
git commit -m "docs(idz5): add ManticoreSearch vs PostgreSQL comparison"
```

## Критерии оценки

| Вес | Критерий |
|-----|----------|
| **10%** | Установка, подключение по MySQL и HTTP |
| **15%** | RT-индекс — корректный DDL, объяснение морфологии и настроек |
| **10%** | Загрузка данных (>= 100K, воспроизводимый скрипт) |
| **25%** | Полнотекстовый поиск — все 5 типов запросов, результаты в checks/ |
| **10%** | Фасетный поиск — FACET, агрегации, объяснение применимости |
| **15%** | Сравнение с PostgreSQL — реальные замеры, заполненная таблица |
| **10%** | UPDATE/DELETE/REPLACE — демонстрация, объяснение отличий от SQL |
| **5%**  | Структура репозитория, README, качество коммитов |

## Бонусы (не обязательно)

- Кластер ManticoreSearch из 2+ узлов с автоматической репликацией.
- Подключение к ManticoreSearch из Python (`manticoresearch` SDK).
- Highlighting (подсветка найденных слов): `HIGHLIGHT()` в запросах.
- Autocomplete / suggest через `CALL SUGGEST` или `CALL KEYWORDS`.
- Percolate-запросы (обратный поиск: «уведомить, когда появится товар с таким описанием»).
- Сравнение трёх систем (PG + CH + Manticore) на одних данных в финальной таблице.
