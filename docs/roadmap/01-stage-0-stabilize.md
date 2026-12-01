# Стадия 0 — Stabilize & Discover (недели 1–2)

**Статус:** NOT STARTED · **Цель:** остановить непосредственный риск утечки/потери данных и подтвердить реальный механизм MySQL-инцидента. [Годовой план](00-year-plan.md).

## Реальная архитектура этой стадии

Работают **только существующие** 4 VM: DEMO/DEV/QA Windows + VM-DB MySQL, TeamCity→Jira→RDP. AWS, SQS, Redis, autoscaling и облачные бюджеты на этой стадии **не существуют**. Улучшения вносятся осторожно в текущую коробочную/демо среду. Схема: [ARCH-STAGES §2](../architecture/11-stage-aware-architecture.md). Это **инцидент в вымышленном задании**, а не подтверждённая реальная утечка в текущем проекте.

## Deliverables

- [ ] P0 безопасность: inventory дампов активности/URL/окон в Dev/QA/Demo, безопасное удаление/обезличивание, ротация ключей DB+LLM, новый секретный канал доставки.
- [ ] Независимая от DB VM копия MySQL и **фактический** restore в изолированное окружение, журнал реального RTO/RPO.
- [ ] Снять thread/connection pool, SQL slow query, lock wait и server max_connections; воспроизвести всплеск, выявить основную гипотезу. [IR-001](../architecture/01-incident-remediation.md).
- [ ] Проверить агентский retry/буфер/идентификаторы batch+event и возможность выделения .NET ingestion. Определить Windows-only dependencies.
- [ ] Измерить активных одновременно агентов, p50/p95 batch size, bytes/event, peak events/s vs HTTP RPS. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Зафиксировать product owner решения: сроки хранения, допустимая потеря/задержка, LLM residency/consent, входит ли LLM в бюджет.

## Ответственные и гейты

**Владелец:** .NET lead + platform owner, sysadmins и QA; privacy owner должен быть назначен. **Gate:** нет необезличенных dumps на non-prod, старые ключи отозваны, restore выполнен, causal evidence инцидента и baseline записаны. **Если нет:** план migration to hosted BLOCKED.

**Доказательства:** risk log; secret rotation evidence (без публикации ключей); restore report; anonymized benchmark; incident timeline. **Текущий статус:** NOT RUN.
