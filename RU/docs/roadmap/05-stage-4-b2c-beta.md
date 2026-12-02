# Стадия 4 — B2C Beta (месяцы 7–9)

> **Сначала о главном.** B2C расширяем небольшими группами пользователей, проверяя квоты, стоимость AI и реальное поведение клиента.
>
> **Язык:** русский · [English edition](../../../EN/docs/roadmap/05-stage-4-b2c-beta.md) · [Словарь сокращений](../ABBREVIATIONS.md). Смысл тестов и ограничения исходной версии не меняются.


**Статус:** NOT STARTED · **Цель:** ограниченная проверка freemium и unit economics после успеха B2B. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

Расширяем **уже работающую S3 Prod инфраструктуру**, а не создаём безусловно новые AWS accounts, TGW, Kubernetes или второй регион: freemium identities, per-user/per-tenant quotas, rate/fairness, AI cost isolation. Возможно, потребуется отдельная retry-safe AI jobs queue. Новая география/архитектурная cell — **только при конкретном доказанном bottleneck**. [ARCH-STAGES §6](../architecture/11-stage-aware-architecture.md).

## Развилки A1 / A2 / B на этой стадии

**Путь A1/A2/B:** для всех — B2C beta cohorts/tenant quotas/consent и реальные cost per active user/report. **A1/A2** сохраняют внешний LLM API с token budgets; **B** использует self-hosted OSS model serving и лимитированный CPU/GPU inference. **Монетизация B:** отдельно измерять paid support, миграцию/интеграции и freemium без нарушения OSS-лицензий; это доход от услуг, не способ «бесплатно» обслуживать пользователей. [Модель](../architecture/13-paid-options-and-oss-economics.md).

## Deliverables

- [ ] Утвердить продуктовые тарифы/квоты, доступ и модель отдельных пользователей/команд, право на удаление/экспорт данных и retention.
- [ ] Не писать собственный billing без необходимости: оценить стороннего PCI-комплаентного провайдера и legal/privacy process.
- [ ] Onboarding небольших когорт с rollout gates и лимитами LLM tokens/requests per tenant; отчёты по себестоимости AI.
- [ ] Rate limits WAF/Cloudflare с API agent-compatible поведением, abuse protection, bot/fraud patterns, origin lock проверен.
- [ ] Перемерить RPS/events/s для реальной доли concurrent users, p95 batch size и bytes/event; повторить SQL/queue stress, поднимать ASG только по capacity и SLO. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Проверить privacy breach drills, B2C cross-tenant authorization tests, зависимость от LLM и retry costs.

## Клиентская и GenAI observability — стадия 05

**S4: расширение по beta cohorts, не массовый rollout.** Диагностика версий/обновлений и редкий авторизованный support-mode по privacy policy; детектирование «молчащих» агентов не должно путать выключенный ноутбук с аварией. AI evaluations на синтетических/разрешённых данных, cost per report/cohort, quotas, sampling. **Gate:** privacy и unit economics доказаны, основной клиентский workload не деградирует. **[TC-031](../../specs/001-hosted-foundation/spec.md#tc-031)/032.**

**Детали и acceptance:** [OBS-CLIENT-001](../architecture/12-client-and-ai-observability.md). **Статус:** NOT STARTED / NOT TESTED.

## Gate

**Владелец:** Product owner + .NET lead + DevOps + QA + privacy/security owner. **Успех:** несколько когорт стабильно выполняют SLO, нет утечки данных, себестоимость tenant и LLM укладываются в согласованный продуктовый бюджет. **Если cost > budget:** ограничить тариф/квоты/рост, а не игнорировать счет. **Статус:** NOT RUN.
