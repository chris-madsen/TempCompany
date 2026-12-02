# Стадия 0 — Stabilize & Discover (недели 1–2)

> **Сначала о главном.** Первые две недели посвящены реальному отказу MySQL, защите клиентских данных и восстановлению бэкапов, а не новой инфраструктуре.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/01-stage-0-stabilize.md) · [Словарь сокращений](../ABBREVIATIONS.md). Исходные выводы и критерии оставлены без изменения.


**Статус:** NOT STARTED · **Цель:** остановить непосредственный риск утечки/потери данных и подтвердить реальный механизм MySQL-инцидента. [Годовой план](00-year-plan.md).

## Реальная архитектура этой стадии

Работают **только существующие** 4 VM: DEMO/DEV/QA Windows + VM-DB MySQL, TeamCity→Jira→RDP. AWS, SQS, Redis, autoscaling и облачные бюджеты на этой стадии **не существуют**. Улучшения вносятся осторожно в текущую коробочную/демо среду. Схема: [ARCH-STAGES §2](../architecture/11-stage-aware-architecture.md). Это **инцидент в вымышленном задании**, а не подтверждённая реальная утечка в текущем проекте.

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** на S0 никаких новых A1 paid support, A2 AWS или B «готового OSS» ещё нет. Здесь исходные Windows VM TeamCity/Jira и инцидент **на сервере коробочного клиента**. Запросить у клиентского администратора доступ к логам/SQL и согласованное окно, проверить реальный buffer/ACK/retry; причину не выдумывать. Все три пути одинаково требуют устранения PII/secrets/backup на внутренних стендах. [Разбор](../architecture/01-incident-remediation.md).

## Deliverables

- [ ] Инвентаризировать TeamCity/Windows Service и роли Dev/QA/Demo; измерить lead time от готовности артефакта до доступного стенда (исходно 1–2 дня); начать безопасный Dev PoC. [DELIVERY-LEGACY](../architecture/14-legacy-windows-delivery.md).

- [ ] P0 безопасность: inventory дампов активности/URL/окон в Dev/QA/Demo, безопасное удаление/обезличивание, ротация ключей DB+LLM, новый секретный канал доставки.
- [ ] Независимая от DB VM копия MySQL и **фактический** restore в изолированное окружение, журнал реального RTO/RPO.
- [ ] Снять thread/connection pool, SQL slow query, lock wait и server max_connections; воспроизвести всплеск, выявить основную гипотезу. [IR-001](../architecture/01-incident-remediation.md).
- [ ] Проверить агентский retry/буфер/идентификаторы batch+event и возможность выделения .NET ingestion. Определить Windows-only dependencies.
- [ ] Измерить активных одновременно агентов, p50/p95 batch size, bytes/event, peak events/s vs HTTP RPS. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Зафиксировать product owner решения: сроки хранения, допустимая потеря/задержка, LLM residency/consent, входит ли LLM в бюджет.

## Клиентская и GenAI observability — стадия 01

**S0: только текущие VM, без облака.** Инвентаризировать существующие Windows/desktop-agent logs, error codes, last-successful-sync, локальный backlog и retry. На синтетических данных воспроизвести offline→sync и проверить, что в логах нет URL/окон/токенов. Нового Collector/endpoint не развертывать. **Gate:** доступна диагностика сбоя синхронизации, согласован реестр допустимых данных. **[TC-029](../../specs/001-hosted-foundation/spec.md#tc-029)/032, DO-01/03.**

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Ответственные и гейты

**Владелец:** .NET lead + platform owner, sysadmins и QA; privacy owner должен быть назначен. **Gate:** нет необезличенных dumps на non-prod, старые ключи отозваны, restore выполнен, записаны установленный симптом, доступные свидетельства, ведущие гипотезы, уровень уверенности и пробелы RCA, baseline измерен или запланирован с владельцем. Отсутствие исторических логов клиента **не блокирует S1**. PII/secrets/restore остаются обязательными P0 gates. Hosted S3 блокируется, пока на S2 не доказаны сверка ACK IDs, восстановление очереди после DB outage и доставка алерта дежурному.

**Доказательства:** risk log; secret rotation evidence (без публикации ключей); restore report; anonymized benchmark; incident timeline. **Текущий статус:** NOT RUN.
