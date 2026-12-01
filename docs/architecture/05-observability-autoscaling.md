# OBS-001. Observability, SLO, алерты и autoscaling

**Статус:** проект; численные пороги ниже — **стартовые гипотезы**, а не SLA. **Контекст:** [capacity](00-capacity-and-system-design-checklist.md), [инцидент MySQL](01-incident-remediation.md), [AWS Hybrid](03-variants-selfhosted-hybrid.md), [SDD](../../specs/001-hosted-foundation/spec.md).

## 1. Два контура наблюдаемости — продукт и инфраструктура

**Продуктовые сигналы:** количество уникальных событий, полученных и подтверждённых пачек, dedup/retry, tenant authorization errors, готовность отчётов и стоимость AI, время рассасывания очереди.  
**Инфраструктурные сигналы:** ALB/EC2/.NET, SQS/consumer, RDS/MySQL, NAT/VPN, CloudTrail/GuardDuty, WAF/Cloudflare, расходы.

**Принципы:** RED для HTTP (Rate, Errors, Duration), USE для ограниченных ресурсов (Utilization, Saturation, Errors), четыре Golden Signals (latency, traffic, errors, saturation). Отдельно SLI/SLO и плановые технические метрики. Эксплуатация без проверки, что **алерт дошёл до ответственного**, не считается завершённой.

## 2. Предлагаемые SLI / SLO

| Сервис | SLI (знаменатель и область) | Предлагаемый SLO (НЕ согласован) | Почему отдельный |
| --- | --- | --- | --- |
| Ingestion availability | Успешные durable ACK / все **валидные, авторизованные** попытки, кроме корректно отклонённых злоупотреблений | 99,9% **в согласованные рабочие часы** | Приём важнее задержки отчётов |
| Ingestion acknowledgement latency | p95 от входа HTTP до durable ack queue | Например, < 500 мс как **только гипотеза** | Не включает SQL processing |
| Event freshness | Возраст самого старого подтверждённого, но ещё не отражённого в БД события | Например, < 5 мин в штатном режиме | Под MySQL outage может временно нарушаться |
| Web availability | Успешные user requests / валидные requests, отдельно read-only degraded mode | Гипотеза 99,9% | DB outage может мешать чтению |
| AI report readiness | % отчетов, созданных к deadline пользователя/организации | Определить product owner, пока UNKNOWN | LLM budget/limit и вечерний batch |
| Recovery | Реальные RTO и RPO из restore/drill | Рабочая гипотеза RTO ≤1ч, RPO ≤15мин | Не равно zero-loss |
| Privacy/security | Количество критических утечек/неавторизованных tenant reads | 0 в тестах и prod | Не заменяется SLO на доступность |

**Нюанс:** некоторые HTTP 429 из-за справедливого quota/abuse — ожидаемая защита; их нужно отдельно учитывать, иначе защитная функция ошибочно считается аварией. 429 честным пользователям в часы пик — реальная деградация.

## 3. Метрики и соответствующие действия

| Компонент | Сигналы | Scale / alert / реакция |
| --- | --- | --- |
| Cloudflare / WAF | Allowed vs blocked, managed challenges, 429/403 by route, 5xx to origin, DDoS patterns | WAF rate rules + расследование false positives; **WAF блокировка — не сигнал для добавления EC2** |
| ALB | RequestCountPerTarget, TargetResponseTime p95/p99, HTTPCode_ELB_5XX, Target_5XX, HealthyHostCount, ActiveConnectionCount | Scale web/ingest ASG по requests/target или validated concurrency; guardrail по CPU/memory, alarms по p95/5xx |
| Ingestion / .NET | accepted_batches/s, events/s, payload_p95, ack_latency, unauthorized, rejected_quota, failed_queue_write, retry, thread pool queue length, GC pause, memory, CPU | ASG tracking на валидированной custom metric batches/s per healthy instance или RequestCountPerTarget; **не только CPU** |
| SQS | ApproximateNumberOfMessagesVisible, NotVisible, ApproximateAgeOfOldestMessage, Sent/Deleted, DLQ count | **Consumers ASG** масштабируется по backlog per worker и processing duration; oldest age — алерт/бизнес-SLI |
| Consumers | processed_events/s, batches/s, processing_duration, retries, DLQ, poison messages, worker CPU/memory, per-tenant fairness, current DB connections | Scale workers только пока DB не насыщена; cap max workers / DB connection budget, suspend scale-out при DB saturation |
| MySQL / RDS | CPU, FreeableMemory, DatabaseConnections, Read/WriteIOPS, Read/WriteLatency, FreeStorageSpace, locks/transactions, slow queries, connection pool wait, failover | Сначала SQL/индексы/producer throttling/consumer caps; **не масштабировать DB автоматически просто по CPU** |
| AI / LLM | jobs queued, completions on-time, p95 inference, provider 429/5xx, retries, tokens/request, cost/tenant, quota usage | Временные idempotent Spot workers, concurrency лимит на внешнюю LLM quota; batch shift по timezone |
| VPN/TGW/NAT | TunnelState, TunnelDataIn/Out, bytes per attachment, packet drops, NAT ErrorPortAllocation / drops | Alert on tunnel down, проверка региональных маршрутов и зависимости on-prem→stage |
| Security | GuardDuty findings, unauthorized IAM changes, Config noncompliance, CloudTrail delivery gaps, secret exposures | Page incident owner по severity, запрет auto-remediation опасных продакшен-прав без approval |
| FinOps | day/month cost by env, spend forecast, anomaly, NAT GB, log ingestion, cost per million accepted events | budget 50/80/100%, расследование всплесков, права на scale-in по SLO |

### Не смешивать алерты с autoscaling

**Scale ingress/web:** допустим target tracking по ALB requests/target (после бенчмарка) + instance CPU ~60–70% как второй сигнал; p95 latency и errors — alarm/guardrail. Min 2 инстанса в двух AZ; проверить N-1; ограничить max в соответствии с бюджетом и DB. Min/max и cool-down — на основе EC2/Windows warmup, обычно заметного, **не копировать пример без тестов**.

**Scale consumers:** AWS рекомендует backlog per instance, а не голую глубину SQS. Пример: если проверенный worker устойчиво обрабатывает **20 batches/s**, а желательный queue waiting time = **60 с**, теоретический backlog target ≈ **1 200 batches per worker**. Это только иллюстрация; нужно учитывать DB IOPS, разный размер batch, возраст старейших сообщений, дедупликацию и резерв. Формула: target_backlog_per_worker = measured_messages_per_second_per_worker × acceptable_queue_wait_seconds. Сама SQS queue age **не равна** количеству сообщений.

**Scale AI:** по ожидаемой продолжительности AI jobs и доступной квоте LLM, не CPU. Spot возможен как дополнительная способность; сохранение задания и duplicate-safe side effects обязательны.

**Не масштабировать:** RDS автоматически по очереди / DatabaseConnections без оценки риска; не расходовать деньги на 100 EC2 при DB capacity 1 000 writes/s.

## 4. Конкретные предварительные alarm-кандидаты (требуют калибровки)

| Сигнал | Warning (гипотеза) | Critical (гипотеза) | On-call действие |
| --- | --- | --- | --- |
| Ingestion valid request 5xx | >1% за 5 мин | >5% за 5 мин | Проверить ALB, SQS, ASG; не выключать приём без согласования |
| Ack p95 | >500 мс 5 мин | >2с 5 мин | Проверить queue write latency, thread pool и размер batch |
| Oldest SQS message age | >2 мин 10 мин | >10 мин 5 мин в рабочие часы | Ограниченный scale workers при DB headroom; расследовать consumer |
| RDS DB connections utilization | >70% безопасного connection budget | >85% + timeout/connection waits | Сократить consumer concurrency, проверить SQL locks |
| RDS FreeStorageSpace | рост/скорость расхода предсказывает <7 дней | <48 часов до заполнения | Storage retention/scale и backup plan, не удалять клиентские данные произвольно |
| LLM provider failure | >5% errors за 15 мин | Reports miss agreed deadline | Backoff, circuit breaker, проверить квоты; не блокировать ingestion |
| GuardDuty high severity / tenant leakage | — | Любой подтверждённый критический finding | Incident response + сохранение доказательств |

**Не page по всем предупреждениям ночью:** warning → ticket/рабочее время; critical data loss, breach, отказ ingestion → pager. Указать настоящих владельцев и эскалацию до запуска.

## 5. End-to-end observability architecture

```mermaid
flowchart LR
  CF["Cloudflare: edge WAF, HTTP"] --> ALB["ALB: request metrics/access logs"]
  ALB --> APP["Windows .NET services; OTel SDK + CloudWatch Agent"]
  APP --> SQS[("SQS metrics / DLQ")]
  SQS --> CON["Consumers / AI jobs; OTel + logs"]
  CON --> RDS[("RDS enhanced metrics / slow queries")]
  APP --> CW["CloudWatch Logs / metrics / traces"]
  CON --> CW
  RDS --> CW
  CF --> SIEM["Security account: audit/alerts"]
  CW --> DASH["Dashboards: ingestion, DB, latency, SLO, AI cost"]
  CW --> EV["EventBridge + SNS / on-call vendor TBD"]
  EV --> RUN["Runbooks + incident owner"]
  CW -.-> LOG[("Log Archive: durable security retention")]
```

**Сквозной trace:** в asynchronous SQS переносить trace context в message attributes/headers, но не PII. Системы telemetry должны ограничивать cardinality: tenant/user/event IDs не как metric labels, а только в авторизованных структурированных логах с политикой удаления. В логах никогда не выводить URL/заголовки окон, тела событий, токены и пароли.

**Для self-hosted:** тот же набор SLI и application metrics, экспортеры OpenTelemetry → Prometheus/Grafana/Loki/Tempo; RabbitMQ Prometheus metrics, MySQL exporter, host metrics. Не снижать требования из-за выбранного хостинга.

## 6. Релизные и эксплуатационные доказательства

- До deployment: dashboards живые, trace связка ingest→queue→consumer→DB работает, критические алерты проверены synthetic test, runbook доступен дежурному.
- Перед B2B pilot: нагрузка 1 млн events/h, восстановление из MySQL down, очередь растёт и очищается, verified ack→row reconciliation, tenant isolation.
- Перед B2C expansion: p95/p99 latency и SLO per cohort, под нагрузкой от 8k к 100k пользователей, test real Windows ASG warmup, DB saturation guardrails, cost per 1 млн событий.
- Раз в квартал: ретроспектива SLO/Error budget, disaster recovery exercise и Well-Architected review.

**Официальные источники:** [AWS backlog per EC2 instance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html); [AWS Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html); [AWS Performance pillar autoscaling](https://docs.aws.amazon.com/wellarchitected/latest/framework/perf02-bp04.html). **Пороговые цифры — не официальные рекомендации AWS для TempCompany, а иллюстративные гипотезы.**
