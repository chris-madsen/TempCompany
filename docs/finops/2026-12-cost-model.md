# FinOps: стоимость Hybrid AWS и Self-hosted, модель на декабрь 2026

**Статус:** предварительная инженерная оценка с **иллюстративными ставками**, не публичный AWS Quote. **Регион модели:** eu-central-1 (Frankfurt). **Горизонт:** первый hosted B2B pilot; НЕ гарантированная мощность для 100 000 одновременных пользователей. **Связанная архитектура:** [self-hosted и hybrid](../architecture/03-variants-selfhosted-hybrid.md), [AWS accounts/IaC](../architecture/04-aws-accounts-and-terraform.md).

> **Ключевой принцип честности:** цены ниже — **не подтверждённые AWS rate-card для конкретного типа инстанса в выбранном регионе**, а ставки для моделирования порядка величин. Их обязательно заменить офертой [AWS Pricing Calculator](https://calculator.aws/) / AWS Price List (регион, классы, ОС, IO, data transfer, логирование) до принятия решения. Ни налогов/VAT, ни фактической стоимости LLM, ни оплаты сотрудников в AWS-сумме нет.

## 1. Какие числа дал заказчик, а что мы предполагаем

- **Из задания:** 200 on-prem клиентов / ~8 000 пользователей, целевой hosted/B2C рост к 100 000 пользователей, 1 млн событий/час в пике, пакет примерно каждые 30 сек, текущая MySQL ~300 ГБ, бюджет «несколько тысяч $/мес».
- **Принято только для примера:** 730 ч/мес, 22 рабочих дня, 8 часов активной отправки; 1 КиБ на сырое событие; ~400 ГБ «горячей» БД в pilot и 500 ГБ S3 archive. Эти цифры **не утверждены**, политика retention неизвестна.
- **В архитектуре pilot:** Prod 2 Windows ingress + 2 Windows web в 2 AZ, 2 Linux consumers, плановые Spot AI workers, RDS Multi-AZ; Staging 1 Windows EC2 + 1 RDS Single-AZ, Network/VPN + TGW, Tooling/Security/LogArchive, on-prem Dev/QA остаются.
- **Внешний LLM** условно за пределами инфраструктурного лимита; при иной трактовке нужны квоты/экономика AI до выбора архитектуры.

### Почему объём хранения критичен

При **1 млн events/h в течение 8 часов**, **1 КиБ/event**:

- 8 млн events/день ≈ **7,6 ГиБ/день** без индексов и репликации;
- 90 таких рабочих дней ≈ **687 ГиБ сырых событий**, не считая имеющихся 300 ГБ и индексов;
- горизонт хранения более 14 дней в MySQL может быстро сделать предположенные «400 ГБ prod RDS» неверными.

**Финансовое следствие:** измерить p95 payload, compression, запросы к hot data, retention и стоимость выборки из S3. Архивирование нельзя делать одной S3 lifecycle policy без приложения, способного читать архив и выполнять удаление по GDPR/tenant.

## 2. Помесячная модель Hybrid AWS (условные USD, 730 часов)

| Статья | Формула / модельная ставка | $/мес |
| --- | --- | ---: |
| Prod Windows EC2 (4 instances) | 4 × 730 ч × **$0,26/ч** | **759,20** |
| Prod Linux consumers (On-Demand baseline) | 2 × 730 × **$0,11/ч** | 160,60 |
| Prod AI jobs (Spot, 2 workers × 5ч × 22д) | 220 instance-hours × **$0,045/ч** | 9,90 |
| Prod RDS MySQL Multi-AZ compute | 730 × **$0,80/ч** (вся HA deployment ставка) | **584,00** |
| Prod RDS storage + extra backup | 400 ГБ × $0,24 + 100 ГБ × $0,12 | 108,00 |
| S3 archive | 500 ГБ × $0,025 (без request/replication) | 12,50 |
| Prod ALB + LCU | 730 × $0,03 + модель LCU $45 | 66,90 |
| Prod SQS Standard + DLQ | 20 млн billable requests × $0,50/млн | 10,00 |
| Prod NAT (2 AZ) + processed GB | 2 × 730 × $0,055 + 300 ГБ × $0,055 | 96,80 |
| Prod internet egress | 300 ГБ × $0,095 | 28,50 |
| Prod CloudWatch metrics / logs / alarms | Плановая сумма, сильно зависит от логов | 180,00 |
| Prod Secrets / KMS | Плановая сумма | 45,00 |
| Staging Windows EC2 | 1 × 730 × $0,26 | 189,80 |
| Staging RDS Single-AZ + storage | 730 × $0,22 + 100 ГБ × $0,14 | 174,60 |
| Staging ALB + NAT | $31,90 + $40,15 | 72,05 |
| Staging SQS + logs | Плановая сумма | 40,00 |
| Network TGW + VPN | 2 attachments × 730 × $0,06 + 100 ГБ × $0,02 + 730 × $0,06 | 133,40 |
| Tooling, Security, Log Archive | Условный общий бюджет | 150,00 |
| DNS / IPv4 / state buckets / прочее | Условный резерв по перечисленным мелким услугам | 70,00 |
| **Базовый прогноз** | Сумма всех статей | **2 891,25** |
| **Риск-буфер 25%** | $2 891,25 × 25% | **722,81** |
| **Плановый потолок pilot** | База + буфер | **≈3 614 USD/мес** |

**Проверка суммы:** $759,20 + $160,60 + $9,90 + $584 + $108 + $12,50 + $66,90 + $10 + $96,80 + $28,50 + $180 + $45 + $189,80 + $174,60 + $72,05 + $40 + $133,40 + $150 + $70 = **$2 891,25**.

**Нельзя трактовать как утверждение цен AWS:** EC2 Windows цену нужно проверить по выбранному instance family/region; RDS Single-AZ/Multi-AZ класс, размер диска, gp3/IOPS и PITR; real NAT/TGW fee и data transfer. Отдельно уточнить затраты ALB LCU, private IPv4, EC2 EBS, SSL/WAF, AWS Backup, data processing и дополнительные security finding fees. Если какой-то компонент ещё не включён, он может съесть буфер.

**SQS request-volume** не следует из events/hour: если агент пачкой пишет 100 событий, может быть один message per batch; если каждое событие — отдельное сообщение, объём requests на порядки выше, плюс длительность хранения и payload constraints. В расчет 20 млн — только иллюстрация.

## 2.1. Аудит пропущенных статей: безопасность, edge и B2C

**Пересчёт арифметики:** 19 строк базовой таблицы суммарно дают **2 891,25 USD**; резерв 25% — **722,81**; вместе **3 614,06 USD**. Это арифметически верно. Но правильная сумма ≠ подтверждённая стоимость AWS.

**Не включены явно или недостаточно определены:** Cloudflare subscription / AWS WAF Web ACL, managed rules/rate requests и WAF logging; GuardDuty per-account usage и protection plans, Security Hub CSPM/Inspector/Config rules; централизованные CloudTrail/S3 data events; Windows EC2 EBS root volumes и snapshots; ALB/IPv4 usage, VPC endpoints, KMS/API requests; нагрузка NAT/TGW во время синхронизации, egress от LLM и traffic ingress/egress; дополнительное логирование tracing/metrics, subscriptions/security subscriptions; LLM token cost и оплату on-call. Некоторые пункты могут частично входить в резерв/общие security line, но **нет доказательства покрытия** — для расчёта их нужно отнести к конкретной строке без double counting.

**Сценарий чувствительности, НЕ тариф Cloudflare/AWS:**

| Неподтверждённая добавка к базовому $2 891,25 | Без резерва | С резервом 25% |
| --- | ---: | ---: |
| 0 (старая модель) | $2 891,25 | $3 614,06 |
| +$200/мес (условный security+edge) | $3 091,25 | **$3 864,06** |
| +$500/мес (условный security+edge) | $3 391,25 | **$4 239,06** |

Приведённые суммы — **не рыночная цена** этих сервисов. Само наличие дополнительных расходов может вывести проект за психологический потолок «несколько тысяч $/мес». Поэтому до первого публичного endpoint — pricing decision: Cloudflare WAF **или** AWS WAF, выбранный tier/rules; GuardDuty включённые планы, логирование, egress, Windows EBS и один реальный AWS Pricing Calculator workbook. См. [SEC-001](../architecture/06-security-devsecops.md).

**Масштабирование на 100 000 активных пользователей:** никакой линейной формулы $/user без concurrent ratio, batch size, bytes/event, hot retention, LLM reports/user и SQL profile. Отдельно оценить B2C cost per active user и 100k registered vs concurrent; документ [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).

**FinOps gate:** после каждого изменения архитектуры и WAF/GuardDuty профиля пересчитать таблицу. Production ramp запрещён, если forecast превышает approved cap и нет изменения бизнес-требований/бюджета.

## 3. Сценарии: экономия и риск превышения бюджета

| Сценарий | Приблизительно $/мес | Что меняется |
| --- | ---: | --- |
| Pilot базовый | 2 891 | Числа из таблицы, до буфера |
| Pilot с risk buffer 25% | 3 614 | Стартовый planning envelope |
| Staging включен 10 ч × 22 дня (вместо 730 ч) | 2 646 до буфера | Экономия **~245** только на Windows EC2 + RDS compute, если допускает QA; fixed storage/NAT/ALB остаются |
| Рост: +4 Windows EC2, увеличение RDS с $0,80→$1,40/ч, +600 ГБ RDS, +1 ТБ egress и +$200 logs | ≈4 527 до буфера | При масштабировании B2C бюджет в «несколько тысяч» легко превышается |

**Интерпретация:** это не стресс-тест до 100 000 пользователей. 4 Windows instances и 400GB RDS не подтверждены нагрузочными тестами; при синхронизации всех 100 000 агентов **100 000 / 30 ≈ 3 333 HTTP RPS**, отдельно от числа событий. Понадобятся capacity planning и работа с SQL, retention и квотами.

## 4. Spot — где оправдан и где нет

AWS Spot даёт прерываемую capacity (предупреждение приблизительно за **2 минуты**, возможны прерывания). Он подходит **лишь для retry-safe, статeless/прерываемых workloads** с внешним durable state и гарантиями повторения. [AWS Spot best practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html).

**Да:**
- вечерняя генерация AI-отчётов, если job хранится в очереди, checkpoint/idempotency защищены, LLM-расходы не задваиваются при retry;
- дополнительная сверхминимальная часть consumers в пиковые часы, при устойчивой On-Demand базовой capacity и обработке прерываний;
- временные CI runners/load-test VMs, только если результат можно пересобрать.

**Нет:**
- MySQL/RDS, RabbitMQ quorum, Site-to-Site VPN/TGW;
- **вся** ingress capacity; обязательный минимум web/ingestion должен работать даже когда Spot отсутствует;
- Windows TempCore, пока не доказаны graceful shutdown, state-free обработка и корректный restart.

**Факт о процентах:** скидка Spot «до 90%» — верхний предел AWS, не обещание экономии 90%. В нашем pilot AI jobs расходуют 220 instance-hours: при условной On-Demand $0,11/ч было бы **$24,20**, при условном Spot $0,045/ч — **$9,90**, экономия всего **$14,30/мес**. Поэтому приоритет FinOps — **не Spot ради Spot**, а RDS sizing, retention, Windows baseline, NAT, idle staging, логирование и LLM token cost.

## 5. Практические оптимизации в порядке ценности

1. **Исправить burst/DB contention:** дешевле, чем постоянно покупать большой SQL instance; queue не заменяет SQL оптимизацию. Target: p95 latency, commits/s, DB connections и cost per 1 млн событий.
2. **Hot/cold retention:** определить доступ к истории и политику удаления персональных данных; агрегаты остаются в RDS, архив только при обоснованной задаче и коде чтения/replay. Проверить стоимость восстановлений.
3. **Сократить Windows footprint:** PoC Linux-совместимости .NET Worker. Если перенос реален, Linux EC2/контейнеры могут быть дешевле Windows — без обязательного EKS.
4. **Stage schedules:** отключать только то, что действительно не нужно ночью, не ломая nightly integration tests; помнить о максимальных ограничениях остановки RDS и оплате постоянных ресурсов.
5. **NAT / VPC endpoints:** добавить S3 gateway endpoint (без hourly charge), при достаточном трафике через AWS APIs сравнить interface endpoints с NAT. Следить за межзональным трафиком и стоимостью TGW.
6. **Логи:** хранить structured metrics вместо полных event payload; короткий retention для verbose logs, отдельный защищённый audit stream. Нельзя экономить ценой невыполнения расследования и обязательств безопасности.
7. **EC2 commitments:** Savings Plans/RI для реально стабильного On-Demand baseline только после недель измерений; Spot — для гибкой добавочной capacity.
8. **LLM FinOps:** стоимость = число reports × средние input/output tokens × тариф модели + retries. Кэшировать разрешённые агрегаты, уменьшать prompt/data, ограничивать вызовы на tenant, бюджетировать отдельно и сравнивать экономику тарифов.

## 6. Self-hosted OSS — оценка полного TCO (не AWS-счёт)

| Статья | Условное допущение | $/мес |
| --- | --- | ---: |
| 12–16 VM / разнесённые failure domains | $60–120 на VM/мес (не подтверждено хостером) | **720–1 920** |
| Внешние backups, disks, traffic, off-site | Диапазон для планирования | **200–900** |
| Дополнительная операционная работа | 40–100 engineer-hours × $45–90/ч | **1 800–9 000** |
| **Очень грубый TCO** | Сумма интервалов | **2 720–11 820** |

Число VM зависит от физического изолирования: 2×HAProxy, 2×ingest, 2×web, 3×RabbitMQ, 3×MySQL, monitoring/backup/CI (часть можно совместить, но тогда вырастет blast radius). Самый дорогой скрытый компонент — поддержка MySQL/RabbitMQ failover, безопасность, дежурства и тесты восстановления. Работа существующих сотрудников тоже имеет альтернативную стоимость; суммирование дополнительных часов с уже оплаченной зарплатой не должно приводить к двойному учёту.

**Ограничение B:** чтобы удовлетворить «без платных лицензий» тестового, надо подтвердить лицензирование хостинга/виртуализации и перенести Windows Service на Linux либо признать вариант infeasible.

## 7. Финансовая эксплуатация (FinOps cadence)

- **Организация счетов:** consolidated billing в management account, separate allocation для network / security / tooling / staging / prod, mandatory tags environment, service, owner, tenant-class (без персональных данных).
- **Ежедневно:** AWS Cost Anomaly Detection + budget alerts на 50/80/100% и forecast; расход LLM по tenant/сутки отдельно, оповещение о необычных токенах.
- **Еженедельно:** правка idle staging, log volume, NAT GB, SQS requests, RDS storage growth, rightsizing по CloudWatch metrics.
- **Ежемесячно:** actual vs estimate, p95 load, cost per million accepted events, cost per active tenant, backup bill, egress и LLM. SLO/error budget проверяются **до** оптимизации.
- **Перед массовым B2C:** измеренные RPS/events/s/batch, storage lifecycle, performance under failure, квоты API и LLM, новая смета и отдельное approval на расширение.

**Критический принцип:** не объявлять инфраструктуру дешевле из-за исключённых LLM API, продакшен-дежурств, резервных копий или информационной безопасности.

## 8. Первичные ценовые источники для перепроверки региона

- [AWS Pricing Calculator](https://calculator.aws/) — обязательная новая смета с классами инстансов.
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) и [Spot](https://aws.amazon.com/ec2/spot/pricing/).
- [RDS for MySQL](https://aws.amazon.com/rds/mysql/pricing/), [RDS Multi-AZ concepts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).
- [SQS](https://aws.amazon.com/sqs/pricing/), [ALB](https://aws.amazon.com/elasticloadbalancing/pricing/), [VPC/NAT](https://aws.amazon.com/vpc/pricing/), [VPN](https://aws.amazon.com/vpn/pricing/).
- [Well-Architected cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html).

**Вывод для защиты:** Hybrid AWS — стартово разумнее при узкой эксплуатации, но **≈$3,6 тыс./мес с резервом** — лишь пример pilot на предположениях; полноценная B2C стоимость требует реальных нагрузочных тестов и Pricing Calculator. Self-hosted OSS не становится бесплатным из-за отсутствия лицензионных сборов.
