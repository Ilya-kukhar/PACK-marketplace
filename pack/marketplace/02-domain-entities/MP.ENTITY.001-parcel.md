---
id: MP.ENTITY.001
name: Посылка
kind: PARCEL
type: entity
status: draft
created: 2026-02-16
updated: 2026-02-18
trust:
  F: 3
  G: domain
  R: 1.0
epistemic_stage: established
sources:
  - AS IS БП доставки курьером тизпост через lm-app.kz.md
  - все сценарии доставки для маркетплейса Teez и логистики TeezPost.md
related:
  - MP.ENTITY.002
  - MP.ENTITY.003
  - MP.ENTITY.004
  - MP.ENTITY.005
tags: [parcel, delivery, fsm, sla, logistics, scenario]
---

# MP.ENTITY.001 — Посылка

> Физический объект, доставляемый получателю по SLA-контракту через логистическую сеть маркетплейса.

## Summary

Посылка — целевая система (SoI) ядра A. Это физическая сущность с измеримыми состояниями, атрибутами и SLA-обязательствами. Каждая посылка проходит конечный автомат состояний от создания заказа до вручения получателю. Посылка доставляется по одному из сценариев TeezPost (SP/PP/PA/AA/AP) и соответствует сценарию маркетплейса (M1/M2) или C2C (C1/C2). В цифровой платформе посылке соответствует digital twin (DP.SOTA.001).

## Сценарии доставки

### Маркетплейс Teez

| Сценарий | Вариант в чекауте | TeezPost-сценарий | Особенности |
|----------|-------------------|-------------------|-------------|
| M1 | ПВЗ (самовывоз) | SP или PP | Недоступно для спецкатегорий (21+) |
| M2 | Доставка курьером (до двери) | PA или AA | Обязателен для товаров 21+ (алкоголь) |

### TeezPost (операционные сценарии)

| Код | Название | Поток |
|-----|----------|-------|
| SP | SinglePoint | ПВЗ → хранение → тот же ПВЗ |
| PP | ПВЗ–ПВЗ | ПВЗ отправителя → склад → ПВЗ получателя |
| PA | ПВЗ–Адрес | ПВЗ → склад → ПВЗ города получателя → курьер до двери |
| AA | Адрес–Адрес | Курьер забирает → склад → курьер доставляет |
| AP | Адрес–ПВЗ | Курьер забирает → склад → ПВЗ получателя |

### C2C через ПВЗ

| Код | Точка входа | Выбор клиента | TeezPost |
|-----|-------------|---------------|---------|
| C1 | Офлайн ПВЗ | Доставка в ПВЗ | PP или SP |
| C2 | Офлайн ПВЗ | Доставка до двери (курьером) | PA |

## Жизненный цикл (FSM)

### Основной путь

```
created → at_warehouse → sorted → in_transit → at_hub → at_pvz → out_for_delivery → delivered
```

### Последняя миля (детализация `out_for_delivery`)

```
at_pvz → [маршрутный лист создан] → out_for_delivery → courier_at_address → delivered
                                                                          ↘ courier_failed → at_pvz (retry)
```

### Состояния (AS IS → To Be BRD коды)

> Колонка **BRD-код** — системный код события из Draft BRD v0.1. To Be-модель, реализация ~1-2 мес.

| Состояние | Описание | BRD-код | Кто фиксирует |
|-----------|----------|---------|---------------|
| `created` | Заказ создан в TeezPost | — | Система |
| `accepted_from_customer` | Принято от отправителя (ПВЗ/xDoc/Курьер) | `ACCEPTED_FROM_CUSTOMER` | ПВЗ / Курьер |
| `handed_to_warehouse` | Передано курьером на склад / магистраль | `HANDED_TO_WAREHOUSE` | Курьер / ПВЗ |
| `accepted_to_linehaul` | Принято на магистраль (межгород) | `ACCEPTED_TO_LINEHAUL` | Магистраль |
| `at_warehouse` | Принято на сортировочном складе | `RECEIVED_FROM_LINEHAUL_FOR_COURIER_FOR_DELIVERY` | Склад |
| `ready_for_pickup` | В ПВЗ/HUB, ожидает выдачи или передачи | `READY_FOR_PICKUP` | ПВЗ / HUB |
| `out_for_delivery` | Передано курьеру для доставки до адреса | `HANDED_TO_COURIER_FOR_DELIVERY` | ПВЗ / HUB / xDoc |
| `delivered` | Выдано получателю (ПВЗ или курьером) | `ISSUED_TO_RECEIVER` / `DELIVERED_TO_RECEIVER` | ПВЗ / Курьер |
| `courier_failed` | Курьер не смог доставить | `NOT_DELIVERED_TO_RECEIVER` | Курьер |
| `expiration_date_end` | Истёк срок хранения в ПВЗ | `EXPIRATION_DATE_END` | ПВЗ / HUB |
| `return_created` | Оформлен возврат | `RETURN_CREATED` | ПВЗ |
| `returned_to_customer` | Выдано/возвращено отправителю | `RETURNED_TO_CUSTOMER` | ПВЗ / Курьер |

### Исключительные состояния

| Состояние | Описание |
|-----------|----------|
| `lost` | Посылка утеряна |
| `damaged` | Повреждена при транспортировке |
| `held` | Задержана (таможня, проверка) |

## Атрибуты

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `parcel_id` | string | Уникальный идентификатор |
| `tracking_number` | string | Трекинг-номер |
| `delivery_scenario` | enum | Сценарий маркетплейса: M1/M2 |
| `teezpost_scenario` | enum | Операционный сценарий: SP/PP/PA/AA/AP |
| `c2c_scenario` | enum | C2C-сценарий: C1/C2 / null |
| `special_category` | enum | `21+` / `fragile` / `null` — влияет на сценарий |
| `weight_kg` | float | Фактический вес в кг |
| `weight_bracket` | enum | 0-1 / 1-2 / 2-5 / 5-10 / 10-15 / 15-20 / 20+ |
| `dimensions_cm` | object | Габариты (Д × Ш × В) |
| `tariff_zone` | enum | `1` (наземная) / `2` (авиа, «Запад») |
| `transport_mode` | enum | `ground` / `air` |
| `origin_node` | ref → MP.ENTITY.002 | Узел отправления |
| `destination_node` | ref → MP.ENTITY.002 | Узел назначения |
| `sla_contract` | ref → MP.ENTITY.003 | Привязанный SLA-контракт |
| `route_sheet` | ref → MP.ENTITY.005 | Маршрутный лист (для last-mile) |
| `current_state` | enum | Текущее состояние FSM |
| `created_at` | datetime | Время создания |
| `sla_deadline` | datetime | Крайний срок по SLA |

## SLA-привязка

- **SLA-таймер стартует**: при переходе в `at_warehouse`
- **SLA-таймер останавливается**: при переходе в `delivered`
- Breach = `delivered_at > sla_deadline` или `delivered` не наступило
- `courier_failed` → посылка возвращается в ПВЗ, диспетчер принимает решение о повторной доставке

## Тарифная модель

| Зона | Транспорт | Логика |
|------|-----------|--------|
| 1 | Наземная (авто) | Базовая зона; SinglePoint всегда зона 1 |
| 2 «Запад» | Авиа (через партнёров) | Если хотя бы одна точка в зоне 2; через Алматы или склад Карагандой |

**Весовые диапазоны**: 0–1 / 1–2 / 2–5 / 5–10 / 10–15 / 15–20 кг, далее +1 кг.

## Аналитические измерения

Ключевые временны́е метки для расчёта lead time:

| Этап | Начало | Конец |
|------|--------|-------|
| First-mile | `created` | `at_warehouse` |
| Middle-mile | `at_warehouse` | `at_pvz` |
| Last-mile | `at_pvz` | `delivered` |
| End-to-end | `created` | `delivered` |

## Связанные документы

- [MP.ENTITY.002 — Узел сети](MP.ENTITY.002-network-node.md)
- [MP.ENTITY.003 — SLA-контракт](MP.ENTITY.003-sla-contract.md)
- [MP.ENTITY.004 — Участник доставки](MP.ENTITY.004-delivery-actor.md)
- [MP.ENTITY.005 — Маршрутный лист](MP.ENTITY.005-route-sheet.md)
- [DP.SOTA.001 — Event-Driven Logistics Digital Twin](../../../PACK-digital-platform-marketplace/pack/digital-platform/06-sota/DP.SOTA.001-event-driven-logistics-digital-twin.md)
- [DP.SOTA.002 — Calibrated ML SLA Breach Scorer](../../../PACK-digital-platform-marketplace/pack/digital-platform/06-sota/DP.SOTA.002-calibrated-ml-sla-breach-scorer.md)
