# DELIVERY-LEGACY — self-service деплой на существующие Windows VM (S0–S1)

> **Сначала о главном.** Прежде чем строить облако, стоит улучшить поставку на существующие Windows-машины: обеспечить самостоятельный деплой на Dev, QA и Demo без постоянного ручного RDP.
>
> **Язык:** русский · [English edition](../../../EN/docs/architecture/14-legacy-windows-delivery.md) · [Словарь сокращений](../ABBREVIATIONS.md). Все исходные решения, расчёты и неутверждённые допущения ниже сохранены.


**Статус:** проект, NOT IMPLEMENTED / NOT TESTED. Не требует AWS. Решает исходное ожидание 1–2 дня между готовностью сборки и доступным стендом. TeamCity уже собирает продукт; Jira остаётся для учёта изменений, но не очередью ручных RDP-операций.

## Полномочия и границы

| Стенд | Кто инициирует | Кто разрешает / исполняет |
| --- | --- | --- |
| Dev | Разработчик выбирает версию либо запускает build | Автоматический TeamCity deployment только в Dev |
| QA | QA выбирает успешно собранный immutable artifact | QA самостоятельно запускает install/rollback; TeamCity исполняет |
| Demo | Назначенный владелец Demo | Подтверждает версию и окно без презентаций; TeamCity исполняет |
| Hosted Prod (S3) | Release owner после QA/security gate | Отдельный pipeline и approval; non-prod роли не имеют доступа |

На исходных Windows VM использовать versioned PowerShell/Ansible over WinRM HTTPS или ограниченный локальный deployment runner, после PoC доступности; не выдавать интерактивный RDP и локальный admin инициатору. Отдельная service identity на окружение, ACL на конкретный service/path, защищённое хранилище секретов, аудит действий, запрет произвольного скрипта/выбора чужого host. При общей VM или MySQL сначала инвентаризировать service names, ports, schema/config paths и ограничить blast radius. Общая VM не означает независимость окружений.

## Процесс

1. TeamCity собирает и тестирует версию TempCore один раз, сохраняет immutable artifact, checksum, build ID и commit. Выбор QA/Demo не запускает пересборку.
2. Пользователь выбирает только разрешённый стенд и успешную версию. Jira автоматически получает ссылку на build/deploy, не требует ручного исполнения сисадмином.
3. Pipeline блокирует параллельные deploy на одну цель; проверяет свободный диск, права, конфигурацию среды и совместимость схемы. Секреты поступают из защищённого environment store, не из артефакта. Dev/QA/Demo используют безопасные fixtures.
4. В согласованное окно остановить именно нужный Windows Service, разместить новую версию в versioned directory, переключить service path/config, запустить, проверить service health, API smoke и доступ к своей схеме. Не обещать zero downtime на одной VM; Demo только вне презентаций, shared DB migration по отдельному согласованию.
5. Если smoke не проходит, остановить rollout, восстановить предыдущий бинарный артефакт и совместимую конфигурацию, перезапустить и повторить health checks. Не откатывать разрушительную SQL-миграцию автоматически: Expand/Migrate/Switch/Contract и отдельный CONTRACT gate. Если rollback не проходит, оповестить platform owner/backend lead, сохранить audit и применить break-glass.
6. Записать actor, environment, artifact digest, время начала/окончания, outcome и rollback. Пользователь получает результат без ожидания человека с RDP.

```mermaid
flowchart LR
  G["Commit"] --> CI["TeamCity build + tests"]
  CI --> A["Versioned artifact + digest"]
  D["Developer"] --> DEV["Dev deploy"]
  Q["QA engineer"] --> QA["QA install / rollback"]
  M["Demo owner"] --> DEMO["Demo approved deployment"]
  A --> DEV
  A --> QA
  A --> DEMO
  DEV --> H["Health / smoke / audit"]
  QA --> H
  DEMO --> H
  H -->|"failure"| R["Previous compatible artifact + config"]
  H --> J["Jira deployment record"]
```

## S0/S1 gates

- S0: инвентаризация Windows Service и существующего TeamCity, конфигураций/схем, baseline времени от готовности артефакта до доступного стенда (из PDF 1–2 дня; точный baseline измерить). Начать PoC на Dev после устранения непосредственных рисков.
- S1: QA **самостоятельно** устанавливает и откатывает одну проверенную сборку без участия сисадмина; Dev и Demo роли проходят positive/negative authorization tests; Demo owner подтверждает окно. Проверяем checksum, smoke, отказ запуска и rollback, изоляцию секретов/конфигураций. Измеряем lead time по тому же определению, публикуем до/после; целевой ориентир ≤30 минут для обычного релиза — гипотеза, не SLA.
- S1 common gate для A1/A2/B как переходного legacy-контура. В B строгий OSS target после S2 требует замену TeamCity/Jira на OSS CI/issue tracking; существующий legacy не объявляется OSS. A2: AWS OIDC foundation отдельно в S1, deployment в AWS Staging только S2, Prod S3.

**Связи:** [IR-001](01-incident-remediation.md), [DB migrations](09-github-actions-and-db-migrations.md), [roadmap S1](../roadmap/02-stage-1-foundation.md), [TC-010/011 и TC-035](../../specs/001-hosted-foundation/spec.md).