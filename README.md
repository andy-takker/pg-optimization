# pg-optimization

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-336791?logo=postgresql&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-E95420?logo=ubuntu&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4B%208GB-A22846?logo=raspberrypi&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-e2--standard--4-4285F4?logo=googlecloud&logoColor=white)
![Курс](https://img.shields.io/badge/курс-10%2F10_занятий-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

## Highlights (course labs)

These are homework labs from a PostgreSQL 18 performance course, run on small lab machines (mostly one GCP e2-standard-4 VM). The numbers hold for these setups and workloads only; each report lists its method and limitations.

- **[Connection pooling, hw02](hw02/)** — direct connections vs PgBouncer vs Odyssey vs HAProxy with up to 500 pgbench clients. From 50 to 500 clients, direct connections lost 31% TPS and PgBouncer 15%, but PgBouncer was not faster at any point on 0.5 ms queries: a pooler limits connections, it does not add TPS. Best pool size was about 2× CPU cores.
- **[Autovacuum tuning, hw07](hw07/)** — update+delete workload. TPS coefficient of variation: 30.7% with defaults, 51.7% with thresholds raised so autovacuum never ran, 11.0% with frequent small autovacuum runs. The tuned mode also had the highest mean TPS (599.8 vs 412.7 with defaults).
- **[Query plans, hw09](hw09/)** — a report over 60M ticket rows. Removing a join fan-out took it from over 180 s (timeout) to 43 s, an index on the foreign key (Index Only Scan) to 12 s, and a materialized view to 0.18 ms per report, at the cost of refreshing it.

Домашние задания практического курса по оптимизации и администрированию **PostgreSQL 18** (10 занятий, все работы готовы). Воспроизводимые эксперименты: тюнинг ОС и СУБД, пулинг соединений, файловые системы, бэкапы и репликация, мониторинг, WAL/checkpoint, автовакуум, проектирование схемы данных, оптимизация запросов и обслуживание СУБД. Каждая работа оформлена единообразно — **стенд, методика, замеры, графики и выводы** со ссылками на исходные логи и конфиги.

Структура каждой работы: `hwNN/README.md` (отчёт) · `hwNN/images/` (графики) · `hwNN/logs/` (команды, сырые замеры, конфиги — для воспроизведения).

## Работы

| ДЗ | Тема | Стенд | Главный результат |
|---|---|---|---|
| [hw01](hw01/) | Первичная настройка ОС и PostgreSQL: бенчмарки и тюнинг | Raspberry Pi 4B | Отключение fsync: ×2.9 TPS на записи; тюнинг памяти: +14% на чтении |
| [hw02](hw02/) | Коннектинг: vanilla vs PgBouncer vs Odyssey vs HAProxy при 500+ коннектах | GCP e2-standard-4 | Пулер — не ускоритель: ваниль быстрее на быстрых запросах, но деградирует вдвое круче; оптимум пула ≈ 2×ядра |
| [hw03](hw03/) | ФС: секционирование по дням, секции на 3 дисках, COPY vs pgloader, ext4/xfs/btrfs | GCP + 3 диска | Pruning: ×49 по ключу, медленнее мимо ключа; COPY ×20 быстрее pgloader; разница ФС ≤15% |
| [hw04](hw04/) | Репликация: синхр./асинхр./каскад, 5 уровней синхронного коммита, hot_standby_feedback | GCP, 3 ВМ | Синхронность вдвое режет запись на `on`; каскад не грузит мастер; `2S_ALL` медленнее кворума |
| [hw05](hw05/) | Мониторинг: VictoriaMetrics + Grafana + postgres/node exporter + vmalert/Alertmanager | GCP, Docker | Стек собирается за минуты без суперюзера (`pg_monitor`); алерт на диск отработал; «нет алерта» ≠ «всё ок» |
| [hw06](hw06/) | Тюнинг WAL/checkpoint: производительность vs надёжность, восстановление, сжатие WAL | GCP e2-standard-4 | `synchronous_commit=off` +80% записи; редкий чекпойнт → дольше восстановление; сжатие WAL ×4.9 на заполненных страницах |
| [hw07](hw07/) | Тюнинг автовакуума на профиле update+delete: убираем пилу TPS | GCP e2-standard-4 | Дефолт = пила (CV 31%), отключение = деградация (CV 52%), частый автовакуум малыми порциями = ровно (CV 11%) и быстрее |
| [hw08](hw08/) | Схема данных: ускорение аналитики Chicago Taxi (10 ГБ) + 300 партиций | GCP e2-standard-4 | matview ×3800 быстрее; индексу нужен VACUUM ANALYZE; 300 партиций во все секции ×10 медленнее, JIT = 3038 функций |
| [hw09](hw09/) | Оптимизация запросов: отчёт по поездкам на 60 млн строк | GCP e2-standard-4 | Декартов взрыв → раздельные агрегаты (>180с→43с); индекс на FK (43→12с); преагрегат 0.18 мс |
| [hw10](hw10/) | Обслуживание СУБД: стенд с проблемами, аудит по чеклисту, pg_repack/pgcompacttable/pg_squeeze | GCP e2-standard-4 | Блоат рушит READ ×6 (лечит REINDEX); VACUUM не жмёт файл; repack/squeeze 16–18с но резкий провал TPS, compacttable ровный но ×24 медленнее |

## Ключевые находки

| | |
|---|---|
| [![fsync](hw01/images/tpcb_tps.png)](hw01/) | [![пулеры](hw02/images/final_500.png)](hw02/) |
| **hw01:** цена fsync на медленном носителе — трёхкратная разница TPS | **hw02:** каждый хоп и каждый лишний серверный коннект стоят TPS |
| [![pruning](hw03/images/pruning.png)](hw03/) | [![кеши](hw03/images/cache_levels.png)](hw03/) |
| **hw03:** секционирование ускоряет только запросы по ключу | **hw03:** рестарт СУБД сбрасывает лишь первый из трёх уровней кеша |
| [![синхронный коммит](hw04/images/sync_levels.png)](hw04/) | [![hot_standby_feedback](hw04/images/hot_standby_feedback.png)](hw04/) |
| **hw04:** цена синхронности растёт `off→remote_apply`; ждать обе реплики дороже кворума | **hw04:** `hot_standby_feedback=on` спасает долгий запрос на реплике от вакуума мастера |
| [![мониторинг PG](hw05/images/grafana_postgres.png)](hw05/) | [![алерт на диск](hw05/images/vmalert_diskspacelow.png)](hw05/) |
| **hw05:** дашборд PostgreSQL под нагрузкой 25k TPS (VictoriaMetrics + Grafana) | **hw05:** алерт `DiskSpaceLow` сработал и доехал до Alertmanager |
| [![производительность vs WAL](hw06/images/perf_matrix.png)](hw06/) | [![сжатие WAL](hw06/images/wal_compression.png)](hw06/) |
| **hw06:** `synchronous_commit=off` +80% записи; `wal_compression` режет WAL ×4.9 | **hw06:** выгода сжатия WAL зависит от данных: ×4.9 на заполненных, ×1.1 на случайных |
| [![пила автовакуума](hw07/images/tps_over_time.png)](hw07/) | [![мёртвые строки](hw07/images/dead_tuples.png)](hw07/) |
| **hw07:** дефолтный автовакуум даёт пилу TPS; частый малыми порциями — ровную линию | **hw07:** `n_dead_tup` во времени: монотонный рост (rare) vs пила (default) vs коридор (tuned) |
| [![способы ускорения](hw08/images/speedup_ways.png)](hw08/) | [![JIT на партициях](hw08/images/jit_partitions.png)](hw08/) |
| **hw08:** matview ×3800 быстрее; индексу нужен VACUUM ANALYZE; 300 партиций ×10 медленнее | **hw08:** JIT на 300 секциях = 3038 функций, +28 с (продолжение hw03) |
| [![лестница оптимизации](hw09/images/optimization_ladder.png)](hw09/) | [![аудит стенда](hw10/images/audit_recovery.png)](hw10/) |
| **hw09:** отчёт на 60 млн строк: декартов взрыв → раздельные агрегаты → индекс → преагрегат (>180с → 0.18мс) | **hw10:** аудит по чеклисту: блоат рушит READ ×6, VACUUM FULL и REINDEX возвращают базлайн |
| [![переупаковка под нагрузкой](hw10/images/repack_under_load.png)](hw10/) | [![жизненный цикл блоата](hw10/images/bloat_lifecycle.png)](hw10/) |
| **hw10:** repack/squeeze быстры (16–18с), но дают резкий провал TPS; pgcompacttable ровный, но ×24 медленнее | **hw10:** VACUUM не сжимает файл; REINDEX жмёт индекс, VACUUM FULL — heap |

## Стенды

- **Raspberry Pi 4B** (4×Cortex-A72, 8 ГБ, microSD) — узкое место IO: эффекты fsync, чекпоинтов и WAL видны невооружённым глазом (hw01).
- **GCP e2-standard-4** (4 vCPU, 16 ГБ, pd-ssd) — повторяет лекционный стенд курса; в разных топологиях:
  - одна ВМ — пулеры, файловые системы, WAL/checkpoint, автовакуум, схема данных, оптимизация запросов, обслуживание (hw02, 03, 06, 07, 08, 09, 10);
  - **3 ВМ** — мастер + две реплики для физической/каскадной репликации и pg_rewind (hw04);
  - **+ Docker** — стек мониторинга в контейнерах (hw05);
  - **+ доп. диски** — секции на pd-ssd/pd-standard, сравнение ФС (hw03).

## Инструментарий

- **Нагрузка и бенчмарк:** [pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- **Пулеры и баланс:** [PgBouncer](https://www.pgbouncer.org/) · [Odyssey](https://github.com/yandex/odyssey) · [HAProxy](https://www.haproxy.org/)
- **Мониторинг:** [VictoriaMetrics](https://victoriametrics.com/) · [Grafana](https://grafana.com/) · [postgres_exporter](https://github.com/prometheus-community/postgres_exporter) · node_exporter · vmalert + Alertmanager
- **Диагностика:** `pg_stat_statements` · `pg_buffercache` · `pageinspect` · `pg_waldump` · `pg_test_fsync` · `pg_stat_progress_*`
- **Репликация и восстановление:** `pg_basebackup` · `pg_rewind` · слоты репликации
- **Обслуживание и переупаковка:** `VACUUM` / `REINDEX CONCURRENTLY` · [pg_repack](https://github.com/reorg/pg_repack) · [pgcompacttable](https://github.com/dataegret/pgcompacttable) · [pg_squeeze](https://github.com/cybertec-postgresql/pg_squeeze) · `pgstattuple`
- **Данные:** [«Тайские перевозки»](https://github.com/aeuge/postgres16book/tree/main/database) (~5 млн строк) · Chicago Taxi (~27 млн строк, 11 ГБ, через [gcsfuse](https://github.com/GoogleCloudPlatform/gcsfuse))
- **Инфраструктура:** GCP Compute Engine · Docker Compose · [pgconfigurator](https://pgconfigurator.cybertec.at/)

## Полезные материалы

- [PostgreSQL: Tuning Your Server](https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server) — стартовый чеклист от сообщества
- [Kernel Resources](https://www.postgresql.org/docs/current/kernel-resources.html) — overcommit, OOM, huge pages
- [Non-Durable Settings](https://www.postgresql.org/docs/current/non-durability.html) — официальный список «скорость в обмен на надёжность»
- [WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html) — checkpoint, max_wal_size, full_page_writes
- [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) — автовакуум и защита от XID wraparound
- [Цикл «Постгрес изнутри» Егора Рогова](https://habr.com/ru/companies/postgrespro/articles/) — буферный кеш, MVCC, индексы, блокировки
- [How to SCRAM with pgBouncer](https://www.crunchydata.com/blog/pgbouncer-scram-authentication-postgresql) — аутентификация через пулер

## Лицензия

[MIT](LICENSE). Учебные материалы курса (презентации, исходные скрипты лектора) в репозиторий не входят и защищены авторским правом их владельцев.
