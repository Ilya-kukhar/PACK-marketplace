---
id: MP
version: 0.1.0
status: draft
created: 2026-02-16
maintainer: Ilya-kukhar
---

# Pack Manifest: Маркетплейс-логистика

## Идентификатор

- **Pack ID**: `MP`
- **Версия**: 0.1.0
- **Статус**: Draft

## Область

**Название**: Маркетплейс-логистика (Казахстан)

**Описание**: Предметная область логистики маркетплейса: доставка посылок, SLA-модель, сеть хабов и ПВЗ, курьерская служба, B2B2C post-модель (post.teez.kz). Целевая система — доставленная посылка.

## Scope

### В scope

- Целевая система: физическая посылка, доставленная получателю по SLA
- SLA-модели: 1 день (маркетплейс), 1-3 дня (B2B2C post)
- Жизненный цикл посылки: от создания заказа до вручения получателю
- Сеть доставки: склад → хаб → ПВЗ → курьер → получатель
- Режимы доставки: наземный (авто), авиационный
- Участники: склад, хаб ПВЗ, конечный ПВЗ, курьер, аэропорт, получатель
- Домены: SLA, трекинг, состояния посылки, исключения и возвраты
- Метрики: SLA compliance rate, delivery time distribution, failure rates

### Вне scope

- Код WMS/TMS-систем (downstream-instrument)
- Финансовые расчёты и биллинг с партнёрами
- Контент каталога маркетплейса (другой домен)
- Архитектура ИТ-систем (PACK-digital-platform)

## Расширенные виды сущностей

| Код | Вид | Описание | Папка |
|-----|-----|----------|-------|
| `PARCEL` | Parcel | Сущность посылки (типы, состояния, атрибуты) | `02-domain-entities/` |
| `ROUTE` | Route | Маршруты доставки и маршрутизация | `02-domain-entities/` |
| `NODE` | Network Node | Узел сети доставки (склад, хаб, ПВЗ) | `02-domain-entities/` |
| `SLA` | SLA Contract | Договор уровня сервиса | `02-domain-entities/` |
| `ACTOR` | Actor | Участник логистической сети | `02-domain-entities/` |

## Entity Index

| ID | Name | Kind | Summary | Status |
|----|------|------|---------|--------|
| MP.ENTITY.001 | Посылка | PARCEL | Физический объект с FSM состояний, сценариями (M1/M2, SP/PP/PA/AA/AP) и SLA | draft |
| MP.ENTITY.002 | Узел сети | NODE | Точка в логистической сети (склад, хаб, ПВЗ, аэропорт), зоны 1/2 | draft |
| MP.ENTITY.003 | SLA-контракт | SLA | Допустимое время доставки и правила breach | draft |
| MP.ENTITY.004 | Участник доставки | ACTOR | Оператор, диспетчер, курьер — с детализацией AS IS процесса | draft |
| MP.ENTITY.005 | Маршрутный лист | ROUTE_SHEET | Группа посылок на курьера; связь Админки ПВЗ ↔ LM app | draft |
| MP.ENTITY.006 | Трекинговое событие | TRACKING_EVENT | Checkpoint: статус + актор + узел + время + комментарий (To Be BRD) | draft |
| MP.ENTITY.007 | Заказ маркетплейса | ORDER | B2C-заказ: WMS-цикл (сборка→упаковка→отгрузка) → посылка TeezPost | draft |

## Upstream dependencies

- [Ilya-kukhar/SPF](https://github.com/Ilya-kukhar/SPF) — Second Principles Framework
- FPF — First Principles Framework (через SPF)

## Downstream outputs

- [Ilya-kukhar/s2r](https://github.com/Ilya-kukhar/s2r) — S2R ядро A.Доставленная-Посылка (governance)
