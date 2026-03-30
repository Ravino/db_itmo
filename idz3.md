# ИДЗ-3. Репликация в ClickHouse

## Цель

Развернуть ClickHouse-кластер с репликацией, понять механику `ReplicatedMergeTree`,
протестировать отказоустойчивость и убедиться, что данные консистентны
между репликами.

## Условия

- Минимум **3 узла** ClickHouse + **3 узла** ClickHouse Keeper (или ZooKeeper).
  Keeper может быть совмещён с ClickHouse-узлами, но это должно быть осознанно обосновано.
- Развёртывание: Docker Compose **или** виртуальные машины.
- Все результаты — текстовые файлы и конфиги. **Скриншоты запрещены.**

## Задание

### Часть 1. ClickHouse Keeper / ZooKeeper

1. Развернуть кворум из 3 узлов Keeper.
2. Проверить здоровье кворума:
   ```bash
   echo ruok | nc keeper1 9181
   echo mntr | nc keeper1 9181
   ```
3. Сохранить вывод `mntr` всех трёх узлов в `checks/keeper_health.txt`.

### Часть 2. Реплицированные таблицы

1. Настроить кластер в `remote_servers`:
   - 1 шард, 3 реплики.
2. Создать таблицу `events` на движке `ReplicatedMergeTree`:
   ```sql
   CREATE TABLE events ON CLUSTER '{cluster}' (
       event_time DateTime,
       event_type LowCardinality(String),
       user_id    UInt64,
       payload    String
   ) ENGINE = ReplicatedMergeTree(
       '/clickhouse/tables/{shard}/events',
       '{replica}'
   )
   ORDER BY (event_type, event_time)
   PARTITION BY toYYYYMM(event_time);
   ```
3. Убедиться, что таблица существует на всех трёх репликах.

### Часть 3. Проверка репликации

1. Вставить **100 000+ строк** в реплику 1.
2. Прочитать данные с реплик 2 и 3 — убедиться в полном совпадении.
3. Проверить `system.replicas`:
   ```sql
   SELECT
       database, table, replica_name,
       is_leader, total_replicas, active_replicas,
       queue_size, inserts_in_queue, merges_in_queue,
       log_pointer, last_queue_update
   FROM system.replicas
   WHERE table = 'events'
   FORMAT Vertical;
   ```
4. Сохранить вывод с каждой реплики в `checks/replicas_status_nodeN.txt`.

### Часть 4. Отказоустойчивость

Провести **три эксперимента** и зафиксировать результаты:

#### Эксперимент A — Потеря одной реплики

1. Остановить реплику 3.
2. Вставить новые данные в реплику 1.
3. Убедиться, что реплика 2 получила данные.
4. Поднять реплику 3, дождаться синхронизации.
5. Показать, что реплика 3 догнала очередь (`queue_size = 0`).

#### Эксперимент B — Потеря Keeper-узла

1. Остановить один узел Keeper.
2. Убедиться, что кворум жив (2 из 3).
3. Вставить данные — должно работать.
4. Остановить второй узел Keeper (кворума нет).
5. Попытаться вставить данные — зафиксировать ошибку.
6. Показать, что `SELECT` по-прежнему работает (данные читаются локально).

#### Эксперимент C — Конфликт данных

1. Остановить реплику 2.
2. Вставить данные в реплику 1.
3. Поднять реплику 2.
4. Показать, что ClickHouse **не допускает** конфликтов:
   репликация детерминирована через лог в Keeper.

### Часть 5. system.replication_queue

Во время синхронизации (эксперимент A, шаг 4) сохранить:

```sql
SELECT * FROM system.replication_queue WHERE table = 'events' FORMAT Vertical;
```

## Структура репозитория

```
idz3/
├── README.md
├── docker-compose.yml          # или Vagrantfile / ansible
├── config/
│   ├── keeper/
│   │   ├── keeper1.xml
│   │   ├── keeper2.xml
│   │   └── keeper3.xml
│   └── clickhouse/
│       ├── cluster.xml         # remote_servers, macros
│       ├── node1_macros.xml
│       ├── node2_macros.xml
│       └── node3_macros.xml
├── sql/
│   ├── 01_create_table.sql
│   └── 02_insert_data.sql
├── scripts/
│   └── generate_events.{py,sh}
└── checks/
    ├── keeper_health.txt
    ├── replicas_status_node1.txt
    ├── replicas_status_node2.txt
    ├── replicas_status_node3.txt
    ├── experiment_a.txt
    ├── experiment_b.txt
    ├── experiment_c.txt
    └── replication_queue.txt
```

## Требования к коммитам

Коммиты должны быть **атомарными и осмысленными**.

Плохо:
```
git add .
git commit -m "done"
```

Хорошо:
```
git commit -m "feat(idz3): add docker-compose with 3 CH nodes and 3 Keeper nodes"
git commit -m "feat(idz3): add ReplicatedMergeTree DDL"
git commit -m "test(idz3): failover experiment A — replica recovery"
```

## Критерии оценки

| Вес | Критерий |
|-----|----------|
| **15%** | Keeper-кворум — корректная настройка, проверка `mntr`, обоснование топологии |
| **20%** | ReplicatedMergeTree — правильный DDL, макросы, `ON CLUSTER` |
| **20%** | Проверка репликации — данные совпадают, `system.replicas` показывает здоровый статус |
| **30%** | Эксперименты A/B/C — полнота проведения, корректные выводы, текстовые логи |
| **10%** | `system.replication_queue` — вывод во время синхронизации с пояснением полей |
| **5%**  | Структура репозитория, README, качество коммитов |

## Бонусы (не обязательно)

- Makefile с целями `up`, `down`, `status`, `test-failover`.
- Автоматизированный скрипт для проведения экспериментов (stop/start контейнеров + запросы).
- Графическое представление топологии в PlantUML (`topology.puml`).
- Мониторинг `system.replicas` через watch-скрипт с записью в лог.
