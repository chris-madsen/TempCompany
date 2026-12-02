# FinOps: A1 paid Self-hosted, A2 paid Hybrid AWS и B strict OSS — экономика по стадиям

> **Сначала о главном.** Цена пилота — сценарная модель, а не счёт AWS. Этот документ отделяет собственно инфраструктурные статьи, поддержку, данные и стоимость обращений к LLM.
>
> **Язык:** русский · [English edition](../../../EN/docs/finops/2026-12-cost-model.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все исходные решения, расчёты и неутверждённые допущения ниже сохранены.


**Статус:** предварительная инженерная оценка с **иллюстративными ставками**, не публичный AWS Quote. **Регион модели:** eu-central-1 (Frankfurt). **Горизонт:** первый hosted B2B pilot; НЕ гарантированная мощность для 100 000 одновременных пользователей. **Связанная архитектура:** [self-hosted и hybrid](../architecture/03-variants-selfhosted-hybrid.md), [AWS accounts/IaC](../architecture/04-aws-accounts-and-terraform.md).

> **Ключевой принцип честности:** цены ниже — **не подтверждённые AWS rate-card для конкретного типа инстанса в выбранном регионе**, а ставки для моделирования порядка величин. Их обязательно заменить офертой [AWS Pricing Calculator](https://calculator.aws/) / AWS Price List (регион, классы, ОС, IO, data transfer, логирование) до принятия решения. Ни налогов/VAT, ни фактической стоимости LLM, ни оплаты сотрудников в AWS-сумме нет.

## 0. Stage FinOps — цена **разных** архитектур S0–S5

**Маркировка исходного PDF:** **A** = платные сервисы (**A1 self-hosted OSS runtime с paid support/backup/edge/LLM**, **A2 Hybrid AWS managed**), **B** = полностью OSS без платных лицензий/managed-сервисов (собственный LLM inference). Старые таблицы AWS ниже относятся к **A2**. [Сравнение, диаграммы и поддержка как доход B](../architecture/13-paid-options-and-oss-economics.md).

**После архитектурного ревью:** [ARCH-STAGES](../architecture/11-stage-aware-architecture.md) — единственный источник стадийного состава. **Нельзя показывать счёт полного Pilot как расходы S0/S1/S2**, и нельзя считать, что весь состав S3 обязан работать с первой недели. Все суммы ниже — **иллюстративные model assumptions**, не AWS Price List/Calculator quote; лицензии Windows, NAT, WAF, LLM и безопасность могут существенно менять оценку.

| Месяцы / стадия | Реальный AWS footprint | Иллюстративный AWS cost per month | Что не включено |
| --- | --- | ---: | --- |
| **S0 (W1–2)** | AWS workload **нет**, только существующие on-prem Windows VM | **$0 новых AWS compute** | Текущие VM, DBA/DevOps часы, backup off-host, безопасность |
| **S1 (W3–8)** | Management/Security/LogArchive + пустой Staging, CI trust / state | **Не оценено:** CloudTrail/S3 events/Config/GuardDuty usage; без ALB/RDS/VPN/TGW | Счёт зависит от включённых security планов, CI scanning и количества событий |
| **S2 (M3–4)** | Staging Windows EC2 + RDS SingleAZ + Redis single-node + ALB/NAT + SQS/logs + опциональный Client VPN; core security/shared | **≈$835.85** базово или **≈$1,044.81** с 25% резервом при включённом Client VPN | Реальные AWS prices, stage DAST/load bursts, storage/egress, отдельные дополнительные security charges |
| **S3 (M5–6)** | Всё из S2 + Prod 2AZ Windows/RDS MultiAZ/Redis HA/SQS/ALB, shared security/logging; **без необязательных TGW/Site-to-Site** | **≈$3,145.45** базово или **≈$3,931.81** с 25% резервом | Cloudflare/AWS WAF реальные rates, новые GuardDuty/Security Hub features, LLM, EBS/snapshot и неопределённые transfer |
| **S4 (M7–9)** | S3 + B2C cohorts/quotas/AI workload | **НЕТ надёжной суммы**, считать отдельно по реальным DAU/concurrency/report tokens | B2C network/DB/retention, payment provider, LLM API |
| **S5 (M10–12)** | S4 + measured scale-out, cells/DR/TGW только если обосновано | **НЕТ надёжной суммы**, требуется новая capacity и finance model | Любое sharding / cross-region / новых аккаунтов/операторов |

**Арифметика исторического S3 all-options:** базовые **$3,278.85** включали $133.40 TGW+Site-to-Site network и $81 Client VPN. Если отказаться от **необязательной** строки TGW+Site-to-Site, модель: $3,278.85 − $133.40 = **$3,145.45**, с запасом 25% **$3,931.81**. Это не «новая котировка», а *what-if* при тех же условных ставках. Если Client VPN вообще не нужен, дополнительно вычитать только его реально подтверждённую стоимость; **без** выдуманной экономии.

**Иллюстративная S2 сумма:** stage EC2 $189.80 + RDS/storage $174.60 + ALB/NAT $72.05 + SQS/logs $40 + Redis $58.40 + Client VPN $81 + shared security/tooling $150 + misc $70 = **$835.85**. S1 baseline не складывается с S2 повторно: это расходы за месяц соответствующего stage. Если Client VPN не нужен до S3, модель дешевле, но права/доступ нужно переосмыслить.

**Стоимость эксплуатации:** строго OSS-only альтернатива S0–S5 отдельно оплачивает VM, offsite backups и эксплуатацию RabbitMQ/MySQL/Redis/HAProxy. Текущий диапазон **$2,840–12,060/мес** относится к *S3 self-hosted production TCO*, а не к S0/S1. S0 — уже оплаченное legacy содержание плюс срочные remediation работы.

**Budget gate:** раньше называлась сумма $4,099/мес, **это исторический all-options pilot**, а не требуемый обязательный состав S3. Новый расчёт без TGW (~$3,932 с reserve) **всё ещё не включает WAF/security/LLM** и может существенно превысить бюджет «несколько тысяч». До открытия internet-facing production обязательны (1) замеры stage capacity, (2) выбранный Cloudflare или AWS WAF тариф, (3) отдельный LLM token cost forecast, (4) AWS Pricing Calculator workbook, (5) решение product owner о бюджете/скоупе. При превышении budget limit нельзя молча убрать HA/security.

## 0.1. Сопоставимая экономика S3 — одна пилотная когорта

Сравниваем **один и тот же** объём B2B-пилота: N активных сотрудников, одна и та же concurrency/batch distribution, events/day, retention, число R успешно сформированных отчётов в месяц, одинаковые минимальные критерии качества AI, RPO/RTO, часы поддержки и две среды (staging + production). Исходные N и R не заданы; 200 коробочных клиентов не являются автоматически hosted cohort. Для демонстрации формулы допустимо N=100, R=2 200 (1 отчёт на сотрудника × 22 рабочих дня), не прогноз. Общие legacy Dev/QA/Demo затраты показывать одинаковой отдельной строкой во всех вариантах; никаких исключений одной стороны. Налоги, разовые миграции и инфраструктурный резерв показывать отдельно.

| Статья, $/мес | A2 — AWS managed | B — OSS self-operated |
| --- | --- | --- |
| Прямой счёт за ресурсы, хранение, трафик, подрядчиков до AI | 3 145,45 — staging+prod, неполная модель; + недоучтённые WAF/security/EBS/transfer и платный support при выборе | 1 040–3 060 — 840–2 160 VM + 200–900 disks/traffic/offsite; прежняя оценка VM **не доказывает покрытие staging**: добавить stage/shared/OSS CI при непокрытии |
| Часы команды / labour | H_A2 часов × единая ставка c: app SRE, SQL, релизы, DR, security и дежурство; **не измерено, не ноль** | 40–100 дополнительных часов × $45–90/ч = 1 800–9 000; проверить фактическое покрытие и staging, не удваивать штатные часы |
| AI для тех же R отчётов | R × a × (t_in × p_in + t_out × p_out)/1 000 000, если тариф за млн токенов; a — среднее число попыток; плюс transfer | R × a × h часов машины на отчёт × p_machine/час + idle provision/energy/storage, если не включены; измерять равное качество и deadline, не считать стоимость только активных секунд при выделенном сервере |
| Общая legacy база | C_legacy (одинаковая) | C_legacy (одинаковая) |
| Неполный subtotal до AI/неучтённых статей | 3 145,45 + H_A2 × c | 2 840–12 060 (прямые + труд); плюс непокрытые staging/shared |
| Полный сравнимый TCO | Не определён | Не определён |

**A1 — запасной платный путь:** тот же общий scope и VM-база, плюс реальная котировка paid DBA/backup/edge/LLM, минус только подтверждённое замещение внутренних часов; не использовать B TCO как цену A1. Подробно §6.1.

**Budget sensitivity:** 3 145,45 × 1,25 = 3 931,81; условный потолок 4 000 оставляет **68,19 USD** до потолка ещё до недоучтённых статей. При одинаковом 25% резерве доступно лишь $54,55 новых базовых расходов. Если потолок включает labour и AI, их включаем в тот же расчёт; если это только infrastructure cash, показываем отдельный полный TCO и отдельные лимиты, не смешиваем. B до AI тоже не доказал попадание в бюджет. До S3 выбрать N/R и квоты по измерениям, получить котировки и approval. Не обещать себестоимость, не сокращать security/HA молча. Выручка B из [отдельной бизнес-модели](../architecture/13-paid-options-and-oss-economics.md) **не вычитается** из пилотных затрат.

## 1. Какие числа дал заказчик, а что мы предполагаем

- **Из задания:** 200 on-prem клиентов / ~8 000 пользователей, целевой hosted/B2C рост к 100 000 пользователей, 1 млн событий/час в пике, пакет примерно каждые 30 сек, текущая MySQL ~300 ГБ, бюджет «несколько тысяч $/мес».
- **Принято только для примера:** 730 ч/мес, 22 рабочих дня, 8 часов активной отправки; 1 КиБ на сырое событие; ~400 ГБ «горячей» БД в pilot и 500 ГБ S3 archive. Эти цифры **не утверждены**, политика retention неизвестна.
- **В архитектуре A2 pilot:** Prod 2 Windows ingress + 2 Windows web в 2 AZ, 2 Linux consumers, плановые Spot AI workers, RDS Multi-AZ и **ElastiCache Redis OSS primary+replica**; Staging 1 Windows EC2 + RDS Single-AZ + **отдельный Redis single-node**; Staging account получает **Client VPN c Microsoft Entra SAML напрямую в stage VPC**, TGW/Site-to-Site и отдельный Network account вводятся только после cost/route review, Tooling/Security/LogArchive; Dev/QA on-prem остаются. AWS cloud deployment выполняется **GitHub Actions OIDC**, а не TeamCity.
- **Внешний LLM** условно за пределами инфраструктурного лимита; при иной трактовке нужны квоты/экономика AI до выбора архитектуры.

### Почему объём хранения критичен

При **1 млн events/h в течение 8 часов**, **1 КиБ/event**:

- 8 млн events/день ≈ **7,6 ГиБ/день** без индексов и репликации;
- 90 таких рабочих дней ≈ **687 ГиБ сырых событий**, не считая имеющихся 300 ГБ и индексов;
- горизонт хранения более 14 дней в MySQL может быстро сделать предположенные «400 ГБ prod RDS» неверными.

**Финансовое следствие:** измерить p95 payload, compression, запросы к hot data, retention и стоимость выборки из S3. Архивирование нельзя делать одной S3 lifecycle policy без приложения, способного читать архив и выполнять удаление по GDPR/tenant.

## 2. Историческая модель A2 — Hybrid AWS *со всеми сетевыми опциями* (условные USD, 730 часов)

**Не использовать как default для S3:** включает TGW + Site-to-Site, которые новая staged architecture не требует. Пересчитанный пример без этих опций — **§0**, для S0/S1/S2 применяются отдельные ограничения.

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
| Prod Redis OSS / ElastiCache 2 nodes, Multi-AZ | **2 × 730 ч × $0,17/ч** (иллюстрация) | **248,20** |
| Staging Windows EC2 | 1 × 730 × $0,26 | 189,80 |
| Staging RDS Single-AZ + storage | 730 × $0,22 + 100 ГБ × $0,14 | 174,60 |
| Staging ALB + NAT | $31,90 + $40,15 | 72,05 |
| Staging SQS + logs | Плановая сумма | 40,00 |
| Staging ElastiCache Redis OSS single-node | **730 ч × $0,08/ч** (иллюстрация) | **58,40** |
| Network TGW + Site-to-Site IPsec (optional) | 2 attachments × 730 × $0,06 + 100 ГБ × $0,02 + 730 × $0,06 | 133,40 |
| AWS Client VPN + Entra SAML | 1 association × 730 ч × **$0,10/ч** + 160 client-connection-hours × **$0,05/ч** (иллюстрация) | **81,00** |
| Tooling, Security, Log Archive | Условный общий бюджет | 150,00 |
| DNS / IPv4 / state buckets / прочее | Условный резерв по перечисленным мелким услугам | 70,00 |
| **Базовый прогноз** | Сумма всех статей | **3 278,85** |
| **Риск-буфер 25%** | $3 278,85 × 25% | **819,71** |
| **Плановый потолок pilot** | База + буфер | **≈4 099 USD/мес** |

**Проверка пересчёта:** исходная модель $2 891,25 + $248,20 (prod Redis) + $58,40 (stage Redis) + $81,00 (Client VPN + connection-hours) = **$3 278,85**. Резерв 25% = $819,7125, сумма **$4 098,5625 ≈ $4 099**. Все unit rates примерные, это не AWS Pricing Calculator.

**Нельзя трактовать как утверждение цен AWS:** EC2 Windows цену нужно проверить по выбранному instance family/region; RDS Single-AZ/Multi-AZ класс, размер диска, gp3/IOPS и PITR; real NAT/TGW fee и data transfer. Отдельно уточнить затраты ALB LCU, private IPv4, EC2 EBS, SSL/WAF, AWS Backup, data processing и дополнительные security finding fees. Если какой-то компонент ещё не включён, он может съесть буфер.

**SQS request-volume** не следует из events/hour: если агент пачкой пишет 100 событий, может быть один message per batch; если каждое событие — отдельное сообщение, объём requests на порядки выше, плюс длительность хранения и payload constraints. В расчет 20 млн — только иллюстрация.

## 2.1. Аудит пропущенных статей: безопасность, edge и B2C

**Пересчёт арифметики:** к прежним 19 статьям добавлены 3 статьи (prod Redis, staging Redis, Client VPN). Базовая сумма **3 278,85 USD**, резерв 25% **819,71 USD**, вместе **4 098,56 USD**. Это арифметически верно. Но правильная сумма ≠ подтверждённая стоимость AWS.

**Не включены явно или недостаточно определены:** Cloudflare subscription / AWS WAF Web ACL, managed rules/rate requests и WAF logging; GuardDuty per-account usage и protection plans, Security Hub CSPM/Inspector/Config rules; централизованные CloudTrail/S3 data events; Windows EC2 EBS root volumes и snapshots; ALB/IPv4 usage, VPC endpoints, KMS/API requests; нагрузка NAT/TGW во время синхронизации, egress от LLM и traffic ingress/egress; дополнительное логирование tracing/metrics, subscriptions/security subscriptions; LLM token cost и оплату on-call. Некоторые пункты могут частично входить в резерв/общие security line, но **нет доказательства покрытия** — для расчёта их нужно отнести к конкретной строке без double counting.

**Сценарий чувствительности, НЕ тариф Cloudflare/AWS:**

| Неподтверждённая добавка к базовому $3 278,85 | Без резерва | С резервом 25% |
| --- | ---: | ---: |
| 0 (после Redis + Client VPN) | $3 278,85 | $4 098,56 |
| +$200/мес (условный security+edge) | $3 478,85 | **$4 348,56** |
| +$500/мес (условный security+edge) | $3 778,85 | **$4 723,56** |

Приведённые суммы — **не рыночная цена** этих сервисов. Само наличие дополнительных расходов может вывести проект за психологический потолок «несколько тысяч $/мес». Поэтому до первого публичного endpoint — pricing decision: Cloudflare WAF **или** AWS WAF, выбранный tier/rules; GuardDuty включённые планы, логирование, egress, Windows EBS и один реальный AWS Pricing Calculator workbook. См. [SEC-001](../architecture/06-security-devsecops.md).

**Масштабирование на 100 000 активных пользователей:** никакой линейной формулы $/user без concurrent ratio, batch size, bytes/event, hot retention, LLM reports/user и SQL profile. Отдельно оценить B2C cost per active user и 100k registered vs concurrent; документ [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).

**FinOps gate:** после каждого изменения архитектуры и WAF/GuardDuty профиля пересчитать таблицу. Production ramp запрещён, если forecast превышает approved cap и нет изменения бизнес-требований/бюджета.

## 3. Сценарии: экономия и риск превышения бюджета

| Сценарий | Приблизительно $/мес | Что меняется |
| --- | ---: | --- |
| Pilot базовый | 3 279 | Числа из таблицы, до буфера |
| Pilot с risk buffer 25% | 4 099 | Стартовый planning envelope |
| Staging включен 10 ч × 22 дня (вместо 730 ч) | ≈3 034 до буфера | Экономия **~245** только на Windows EC2 + RDS compute, если допускает QA; fixed storage/NAT/ALB остаются |
| Рост: +4 Windows EC2, увеличение RDS с $0,80→$1,40/ч, +600 ГБ RDS, +1 ТБ egress и +$200 logs | ≈4 915 до буфера | При масштабировании B2C бюджет в «несколько тысяч» легко превышается |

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

## 6. B — Strict OSS VM: оценка TCO без собственного LLM (не AWS-счёт)

| Статья | Условное допущение | $/мес |
| --- | --- | ---: |
| 14–18 VM / разнесённые failure domains | $60–120 на VM/мес (не подтверждено хостером); включая Redis OSS HA primary/replica/Sentinel | **840–2 160** |
| Внешние backups, disks, traffic, off-site | Диапазон для планирования | **200–900** |
| Дополнительная операционная работа | 40–100 engineer-hours × $45–90/ч | **1 800–9 000** |
| **Очень грубый TCO** | Сумма интервалов | **2 840–12 060** |

Число VM зависит от физического изолирования: 2×HAProxy, 2×ingest, 2×web, 3×RabbitMQ, 3×MySQL, Redis OSS HA (primary/replica + 3 Sentinel voters на независимых узлах), monitoring/backup/CI. Если часть Sentinel и observability размещается на существующих VM, нужен доказанный failure-domain и RAM budget; совмещение может увеличить blast radius. Самый дорогой скрытый компонент — поддержка MySQL/RabbitMQ failover, безопасность, дежурства и тесты восстановления. Работа существующих сотрудников тоже имеет альтернативную стоимость; суммирование дополнительных часов с уже оплаченной зарплатой не должно приводить к двойному учёту.

**Ограничение B (Strict OSS):** чтобы удовлетворить «без платных лицензий» тестового, надо подтвердить лицензирование хостинга/виртуализации и перенести Windows Service на Linux либо признать вариант infeasible.

## 6.1. A1: paid Self-hosted OSS — дополнительная коммерческая эксплуатация

**A1** использует похожий на B набор VM+MySQL+RabbitMQ+Redis+HAProxy, но **покупает** платную поддержку/managed off-site backup, внешний LLM API и при необходимости коммерческий edge/security сервис. **Нельзя** сравнивать его по старой OSS VM смете, не добавив эти расходы.

| Статья A1 | Способ расчёта | Проверить до S3 |
| --- | --- | --- |
| VM/runtime + offsite backups | База условной VM-модели §6 (без двойного учёта labour) | Настоящая цена и независимый failure domain |
| Contracted DBA/on-call | SLA fee или hourly retainer + incident charges | Кто отвечает ночью, restore/failover, штрафы и исключения |
| Paid backup/edge/monitoring | Тариф + данные + requests + retention | PII/DPA, SLO, доступ к logs и стоимость restores |
| External LLM | input/output tokens × reports + retries + data egress | Tenant quotas, provider rate limits, privacy |
| **A1 total** | VM+storage+external SLAs+LLM+операционные часы, **без double counting** | **Не оценено:** нужны предложения, не выдумывать цены |

**Stage A1:** S0 baseline legacy VM/P0 → S1 contracts/Linux PoC → S2 собственный staging → S3 own-VM HA+external SLA → S4/5 B2C по фактическим запросам. Размер контрактного SLA нужно сопоставить с собственными engineer-hours и проверить zero-loss/DR, а не считать внешнюю поддержку гарантией надёжности.

## 6.2. B: честная стоимость strict OSS + модель монетизации

**B не использует** платный внешний LLM API, коммерческие managed DB/queue/cache/CI и BUSL Terraform. Ему нужен **собственный OSS-serving и допустимая OSS AI модель** — CPU/GPU серверы/драйверы/электричество/квоты отчётов могут стать **крупнейшим компонентом стоимости**. Поэтому §6 диапазон **$2 840–$12 060/мес не включает self-hosted inference**, нельзя заявлять «B укладывается в несколько тысяч» без PoC.

| Стадия B | TCO составляющие | Денежная оценка |
| --- | --- | --- |
| S0 (W1–2) | Existing Windows VM; ещё **не OSS stack**. Временная миграция/безопасность | Зависит от текущего хостера и команды |
| S1 (W3–8) | Linux/.NET portability, OSS license audit, OpenTofu/CI, self-hosted LLM feasibility | Дополнительные инженерные часы, не оценено |
| S2 (M3–4) | Stage Linux VM, MySQL/Rabbit/Redis, локальный OSS inference quality/load tests | VM+CPU/GPU+staff, не оценено |
| S3 (M5–6) | Собственная HA VM инфраструктура, 24×7 покрытие и независимые backups, OSS LLM pool | §6 VM TCO + **собственные AI compute и staffing сверх старой модели**, требуется quote |
| S4/S5 | Freemium/поддержка/интеграции и рост compute | Cost per report/tenant, без линейных допущений |

**Монетизация B — не запрет и не гарантия прибыли:** платные support contracts 8×5 / 24×7, внедрение и миграция, обучение, аудит надёжности, интеграции, подписка B2C freemium на собственных OSS-серверах. Это **выручка TempCompany за услуги**, а не платная программная лицензия. Условный сценарий из архитектуры: **200×20%×$300 = $12 000/мес выручки**, **не прибыль**, расходы на штат/LLM/VM/страховые риски вычесть. [Таблица моделей дохода и unit economics](../architecture/13-paid-options-and-oss-economics.md#4-монетизация-b-oss--бесплатно-для-клиентов).

**Верификация B перед pilot:** убедиться, что *все потребляемые* компоненты OSS, Windows service переносится, драйверы и веса LLM лицензированы и качество отчёта приемлемо. Если внешний LLM остаётся, **это A1 или A2, но не строгий B**. Если компания намерена открыть также исходники TempCore, нужна отдельная правовая/продуктовая стратегия.

## 7. Финансовая эксплуатация (FinOps cadence)

- **Организация счетов:** consolidated billing в management account, separate allocation для network / security / tooling / staging / prod, mandatory tags environment, service, owner, tenant-class (без персональных данных).
- **Ежедневно:** AWS Cost Anomaly Detection + budget alerts на 50/80/100% и forecast; расход LLM по tenant/сутки отдельно, оповещение о необычных токенах.
- **Еженедельно:** правка idle staging, log volume, NAT GB, SQS requests, RDS storage growth, rightsizing по CloudWatch metrics.
- **Ежемесячно:** actual vs estimate, p95 load, cost per million accepted events, cost per active tenant, backup bill, egress и LLM. SLO/error budget проверяются **до** оптимизации.
- **Перед массовым B2C:** измеренные RPS/events/s/batch, storage lifecycle, performance under failure, квоты API и LLM, новая смета и отдельное approval на расширение.

**Критический принцип:** не объявлять инфраструктуру дешевле из-за исключённых LLM API, продакшен-дежурств, резервных копий или информационной безопасности.

## 8. Изменения модели от 1 декабря 2026

Добавление Redis не гарантирует снижение стоимости MySQL: если hit ratio низок, затраты на Redis окажутся чистой надбавкой. Spot не применяем к stateful Redis или к единственному источнику ingestion. Для AWS Client VPN SAML-авторизация через Microsoft Entra ID не отменяет почасовые charges endpoint и подключённых пользователей; в некоторых топологиях число target association и TGW charges выше, чем принятые иллюстративные 1 association и 160 user-hours. Стоимость и безопасность должны проверяться до утверждения бюджета. **Новая пилотная оценка с резервом превышает $4 000/мес** — честный budget warning, а не повод незаметно убрать Multi-AZ.

## 9. Первичные ценовые источники для перепроверки региона

- [AWS Pricing Calculator](https://calculator.aws/) — обязательная новая смета с классами инстансов.
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) и [Spot](https://aws.amazon.com/ec2/spot/pricing/).
- [RDS for MySQL](https://aws.amazon.com/rds/mysql/pricing/), [RDS Multi-AZ concepts](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Concepts.MultiAZSingleStandby.html).
- [SQS](https://aws.amazon.com/sqs/pricing/), [ALB](https://aws.amazon.com/elasticloadbalancing/pricing/), [VPC/NAT](https://aws.amazon.com/vpc/pricing/), [VPN](https://aws.amazon.com/vpn/pricing/).
- [Well-Architected cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html).

**Вывод для защиты:** Hybrid AWS — стартово разумнее при узкой эксплуатации, но **≈$3.93 тыс./мес с резервом по условной модели без TGW/Site-to-Site (вместо исторических $4.1 тыс.)** — лишь пример pilot на предположениях; полноценная B2C стоимость требует реальных нагрузочных тестов и Pricing Calculator. Self-hosted OSS не становится бесплатным из-за отсутствия лицензионных сборов.

**Подробные технические решения:** [Redis](../architecture/10-redis-role-and-failure.md), [Client VPN c Entra](../architecture/08-identity-and-vpn.md), [GitHub Actions OIDC](../architecture/09-github-actions-and-db-migrations.md).


## 10. Отдельная стоимость Client Diagnostics и GenAI Observability

[OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md) добавляет новый необязательный **по бизнес-потоку**, но полезный диагностический поток, который раньше в pilot смету не включался как отдельный источник нагрузки.

**Стресс-пример (НЕ прогноз):** 100 000 одновременно online desktop-агентов × отдельная отправка диагностики раз в 300 сек → **≈333 req/s**; за 8 часов **9 600 000 диагностических запросов**. При дополнительном payload **1 KiB** это **≈9,16 GiB/8ч без TLS/HTTP/logs**. Стоимость может быть выше из-за хранения логов, метрик, traces, CloudWatch/Collector и WAF/ALB тарификации. 100k active ≠ 100k concurrent.

**Финансовая стратегия по стадиям:**
- S0: инвентаризация уже существующих логов **без новой AWS статьи**; S1: PoC/schema без prod runtime.
- S2: staging synthetic cost measurement — отдельно diagnostics API/Collector, trace volume, log ingestion.
- S3: pilot B2B — low-volume sampling/allowlist/retention, отдельный бюджет per tenant/day; это новая потенциальная статья **вне прежней baseline сметы**.
- S4/S5: cohort sampling, dynamic disable and log-retention caps, cost per 1k agent-days, перегруженные или high-cardinality метрики блокируются.

**Не включать наивно 100% client traces**, иначе эксплуатационные расходы могут быть больше выгоды диагностики. Отдельный heartbeat не нужен, если sync уже даёт нужный health signal. **Нельзя утверждать, что прежние $2 891 / $3 614 в pilot включают новый клиентский telemetry pipeline.** Считать по Pricing Calculator и реальным samples, без выдуманной цены за span.
