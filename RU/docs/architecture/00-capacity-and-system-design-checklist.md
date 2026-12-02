# CAP-001. Расчёт нагрузки, capacity planning и контроль полноты System Design

> **Как читать документ.** Расчёт показывает, почему миллион событий в час нельзя приравнивать к миллиону HTTP-запросов. Размеры серверов нужно выбирать только после измерения пачек, конкурентной нагрузки и работы MySQL.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/00-capacity-and-system-design-checklist.md) · [Расшифровка сокращений](../ABBREVIATIONS.md).
>
> Статусы, факты задания, гипотезы, расчёты и технические ограничения сохранены. Ссылки на проверяемые требования ведут к соответствующим пунктам спецификации.


**Статус:** проектная модель, НЕ измерение. **Источник фактов:** «Brokeree test.pdf», страницы 1–3. **Дата:** 2026-12-01. **Главный вывод:** прежняя оценка 278 событий/с — только среднее для заявленного пикового часа; количество HTTP-запросов, peak concurrency, время обработки, объём хранения и необходимые инстансы из задания не следуют.

## 1. Исходные данные и глоссарий величин

| Параметр | Откуда | Значение / статус |
| --- | --- | --- |
| Текущие клиенты | Задание | 200 B2B-инсталляций, ~8 000 пользователей суммарно, сейчас не централизованно |
| Цель года | Задание | ~100 000 активных пользователей B2C/hosted (не тождественно одновременно работающим агентам) |
| Интервал отправки | Задание | Примерно раз в 30 с **в рабочие часы** |
| Поток событий | Задание | Около 1 000 000 **событий** в час в пике |
| Размер базы | Задание | ~300 ГБ в нынешней демо/тестовой MySQL, не объём будущего hosted-prod |
| Число одновременных агентов | Не дано | Нужно измерить |
| События в пачке, байты на событие, коэффициент сжатия | Не дано | Нужно измерить |
| Latency / p95, QPS чтения, доля AI и concurrency LLM | Не дано | Нужно измерить |
| Retention, privacy, RPO/RTO, LLM rate limits | Не дано | Решение владельца; по умолчанию не выдумывать |

**Формулы:**
- Число HTTP batches/s = N_active_agents / T_batch_seconds, **если все N реально отправляют каждую пачку**;
- Events/s = batches/s × E_events_per_batch;
- Events/hour = 3 600 × events/s;
- При заданных events/hour и batch size: batches/s = events/hour / (3 600 × events_per_batch);
- Условный входной трафик payload byte/s = events/s × mean bytes/event (без HTTP/TLS overhead);
- Требуемые consumers ≈ ceil(throughput_batches/s / measured sustainable_batches_per_consumer/s / target_utilization), после расчёта DB ceiling;
- Срок очистки очереди ≈ backlog_messages / (total_processing_rate_messages/s − incoming_rate_messages/s), если знаменатель положителен; при неположительном **очередь растёт**.

## 2. Главная неоднозначность и таблица сценариев

В задании одновременно фигурируют **1 млн событий/ч**, **100 000 активных пользователей** и **каждые 30 с**. Это возможно, только если малая доля агентов отправляет непустые пачки или у клиентов различаются интервалы/нагрузка. Формулы при постоянной активности:

| Сценарий | Активные одновременно агенты | Средняя пачка | HTTP batches/s | Events/hour |
| --- | ---: | ---: | ---: | ---: |
| Равенство 1 млн/ч, 1 событие/пачку | ~8 333 | 1 | ~277,8 | ~1 000 000 |
| Равенство 1 млн/ч, 10 событий/пачку | ~833 | 10 | ~27,8 | ~1 000 000 |
| Равенство 1 млн/ч, 50 событий/пачку | ~167 | 50 | ~5,6 | ~1 000 000 |
| 100 000 агентов постоянно, 1 событие/пачку | 100 000 | 1 | ~3 333 | **12 млн событий/ч** |
| 100 000 агентов постоянно, 10 событий/пачку | 100 000 | 10 | ~3 333 | **120 млн событий/ч** |

В сценарии «100 тысяч одновременно» мы не вправе автоматически считать всё ещё 1 млн событий/ч. Наоборот, **для 1 млн/ч средняя доля одновременно отправляющих агентов × число событий/пачку ≈ 0,08333**. Например, пачка из 10 событий предполагает ~0,83% непрерывно отправляющих агентов, если остальные ничего не присылают в этот час. Это НЕ оценка реального пользовательского поведения: это обнаруженная неоднозначность.

### Burst после выходных

| Burst | Расчёт | Только гипотеза |
| --- | --- | --- |
| 20% от 100 000 агентов отправят в одну десятую секунду? | Нереалистичный экстремум — не принимать без задачи | Требует трассировки поведения клиента |
| 20 000 агентов отправят за 10 секунд | ~2 000 batches/s; с 10 событиями/пачку — ~20 000 events/s | Отдельный chaos/load test, НЕ размер продакшена |
| 100 000 агентов отправят за 10 секунд | ~10 000 batches/s, размер события не определён | Верхний stress-сценарий, не оплачиваем его постоянной мощностью без SLA |

**Антишквал:** клиентский jitter/backoff, ограничение payload/batch, quota per tenant, HTTP backpressure и durable SQS; ASG не масштабируется мгновенно, поэтому для короткого burst нужны начальная свободная ingress capacity, admission control и очередь.

## 3. Сетевая, DB и storage модели

**Пример (не факт):** 1 КиБ сырого payload на событие × 1 млн событий/ч = 0,954 ГиБ/ч ≈ 0,271 МиБ/с в среднем; 8 часов такой нагрузки ≈ 7,63 ГиБ/день; 22 рабочих дня ≈ 167,85 ГиБ/месяц; 90 рабочих дней ≈ 686,65 ГиБ **сырых** payload. Без учёта TLS, HTTP headers, JSON overhead, индексов, WAL/binlog, агрегатов, backup, репликации, дедупликации и retention. Формулы верны, только если «1 КиБ» действительно означает 1 024 байта сериализованных данных.

**Не путать 300 ГБ текущей БД с базовой ёмкостью нового production:** она может быть набором демо/тестовых клиентских дампов с нехарактерным распределением.

**Пример модели:** storage_hot ≈ retained_events × indexed_bytes/event × replication/copies factor + aggregates + metadata. **Не умножать RDS Multi-AZ standby storage второй раз поверх выставленной цены**, если опубликованный тариф уже включает оба узла. Горячий горизонт по данным устанавливается политикой privacy и реальными запросами; S3 архив требует отдельной логики выгрузки/удаления/replay.

**DB capacity:** число соединений ≠ полезная пропускная способность. Бенчмарком фиксировать transactions/s, rows/s, p95 SQL query, CPU, locks, buffer pool hit, IO latency/IOPS, read/write QPS, размер batch commit и connection pool waits. Scale up RDS — крайняя мера после indexes/queries/retention и ограничения consumers.

## 4. AI / Web / B2C — отдельно от ingestion

- **Чтение:** DAU × число открытий кабинета/сессии × число запросов/API-call; этих параметров нет, поэтому web RPS не оценён. Для начала измерить p95/p99 GET/POST отдельно.
- **Вечерние отчёты:** reports/day × LLM requests/report × input/output tokens × тариф и коэффициент retries; не складывать с событиями/сек. Лимиты внешнего LLM, cost/tenant, кэширование и распределение по часовым поясам.
- **Выручка/freemium:** conversion, retention, SLA, максимальные запросы от бесплатного пользователя — решение product owner. Без этого 100 000 пользователей не гарантируют окупаемость.
- **B2C launch:** нагрузка/хранилище/доступность считаются заново в месяцы 7–12; «≈$4,1 тыс./мес» из FinOps — **только pilot**, не доказанная стоимость B2C.

## 5. Как выбрать размеры и количество инстансов

Бенчмарк выполняется в staging/нагрузочном isolated env на реальных типах workload (без персональных данных):
1. Узнать **реальный batch distribution p50/p95/p99**, размер payload, N concurrent, mean/peak/99p RPS, число events/s, запись/чтение, LLM.
2. Определить на одной EC2 sustainable batch/s и p95 ack latency **при 50–70% CPU и достаточном запасе memory/threads**. Это экспериментальная стартовая зона, не универсальная норма.
3. Измерить производительность **одного consumer** (messages/s) и MySQL commit ceiling; задавать max workers не выше connection/IOPS ограничения БД.
4. Размер production ingress/web — минимум **2 инстанса в 2 AZ** при сценарии потери зоны, причём проверить N-1 capacity. Если одного из двух не хватает для согласованной нагрузки, число/тип надо увеличить.
5. Масштабироваться по workload-метрикам и lag, а не только CPU. Рассчитать cold-start EC2/Windows boot и pre-warm capacity перед утренним пиком; Spot не использовать как единственный ingestion.
6. Нагрузочный тест: 1 млн событий/час, bursts 2k/10k batches/s **как отдельные стресс-режимы**, 15–20 минут потери MySQL, многопользовательский tenant flood, lag и drain. Пиковые 10k/s НЕ обещаются SLA без выделенного бюджета и стендовых результатов.
7. Подтвердить стоимость конфигурации в AWS Pricing Calculator и обновить FinOps.

### Физические лимиты (собрать до claim «выдерживает 100k»)

ALB targets/LCU, EC2 network bandwidth и warmup, SQS message size и throughput, SQS retention и DLQ, RDS max_connections/IOPS/свободное место, LLM quotas, NAT/TGW and Internet egress; для .NET — GC, thread pool, connection pool, background job queue. AWS quotas и региональные значения проверять по настоящему аккаунту.

## 6. Матрица System Design: что есть и чего пока нет

| Измерение | Статус документации | Доказательность |
| --- | --- | --- |
| Problem / goals / scope | [PRD-01](../prd/01-hosted-b2b.md) | Факты задания |
| User journeys / функциональные сценарии | [SDD-спецификация](../../specs/001-hosted-foundation/spec.md) | Предложенные acceptance |
| NFR / SLO / SLA / RTO / RPO | [PRD-02](../prd/02-production-readiness.md) | Значения пока не утверждены |
| Capacity and back-of-envelope | **Этот документ** | Вычисления и сценарии; sizing НЕ подтверждён |
| API / idempotency / consistency | [DDD/DFD](02-ddd-and-dfd.md), SDD | Контракт агента/TempCore неизвестен |
| Data model / tenant isolation | DDD/DFD, [Security](06-security-devsecops.md) | Требуется код и негативные тесты |
| Availability / failure domains / DR | [A/B](03-variants-selfhosted-hybrid.md), [Incident](01-incident-remediation.md) | Не проводились drill/failover |
| Security / privacy / threat model | [Security](06-security-devsecops.md) | Риск реальных дампов — P0 |
| Observability / autoscaling | [Observability](05-observability-autoscaling.md) | Гипотезы порогов, нужны нагрузочные тесты |
| Network / IAM / AWS accounts | [AWS/IaC](04-aws-accounts-and-terraform.md) | Концепция, не deployed |
| Reliability / managed vs self-hosted | [A/B](03-variants-selfhosted-hybrid.md) | Выбор с trade-offs |
| FinOps / operating economics | [FinOps](../finops/2026-12-cost-model.md) | Арифметика, **не rate-card** |
| Operations / release / ownership | [PRD-02](../prd/02-production-readiness.md) | Требует назначения людей |
| Year roadmap / risk gates | [12-month roadmap](../roadmap/00-year-plan.md) | План, не утверждённые сроки |
| Скрытые риски / out of scope | README, ADR, QUESTIONS | Указаны, не исправлены |

## 7. Что считать доказательством

Никаких утверждений «выдерживает», «соответствует WA», «отвечает SLA» до **нагрузочных тестов, инцидентных учений, контроля стоимости, privacy-аудита, security gates и owner approval**. Все предложенные пороги выделять как предположения.

**Источники:** [AWS EC2 Auto Scaling по пользовательским метрикам](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html), [AWS SQS backlog per instance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html).


**Дополнительная оценка capacity:** Redis read hit/miss и fallback SQL request amplification, p95 Redis latency, consumer/backlog; Client VPN user connections, GitHub Actions deploy capacity, миграционные SQL locks. Данные не позволяют выбрать тип Redis/EC2 без нагрузочного теста.
