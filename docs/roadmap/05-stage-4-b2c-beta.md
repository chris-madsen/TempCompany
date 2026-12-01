# Стадия 4 — B2C Beta (месяцы 7–9)

**Статус:** NOT STARTED · **Цель:** ограниченная проверка freemium и unit economics после успеха B2B. [Годовой план](00-year-plan.md).

## Реальная архитектура стадии

Расширяем **уже работающую S3 Prod инфраструктуру**, а не создаём безусловно новые AWS accounts, TGW, Kubernetes или второй регион: freemium identities, per-user/per-tenant quotas, rate/fairness, AI cost isolation. Возможно, потребуется отдельная retry-safe AI jobs queue. Новая география/архитектурная cell — **только при конкретном доказанном bottleneck**. [ARCH-STAGES §6](../architecture/11-stage-aware-architecture.md).

## Deliverables

- [ ] Утвердить продуктовые тарифы/квоты, доступ и модель отдельных пользователей/команд, право на удаление/экспорт данных и retention.
- [ ] Не писать собственный billing без необходимости: оценить стороннего PCI-комплаентного провайдера и legal/privacy process.
- [ ] Onboarding небольших когорт с rollout gates и лимитами LLM tokens/requests per tenant; отчёты по себестоимости AI.
- [ ] Rate limits WAF/Cloudflare с API agent-compatible поведением, abuse protection, bot/fraud patterns, origin lock проверен.
- [ ] Перемерить RPS/events/s для реальной доли concurrent users, p95 batch size и bytes/event; повторить SQL/queue stress, поднимать ASG только по capacity и SLO. [CAP-001](../architecture/00-capacity-and-system-design-checklist.md).
- [ ] Проверить privacy breach drills, B2C cross-tenant authorization tests, зависимость от LLM и retry costs.

## Gate

**Владелец:** Product owner + .NET lead + DevOps + QA + privacy/security owner. **Успех:** несколько когорт стабильно выполняют SLO, нет утечки данных, себестоимость tenant и LLM укладываются в согласованный продуктовый бюджет. **Если cost > budget:** ограничить тариф/квоты/рост, а не игнорировать счет. **Статус:** NOT RUN.
