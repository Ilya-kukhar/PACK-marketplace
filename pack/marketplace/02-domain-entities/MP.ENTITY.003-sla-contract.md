---
id: MP.ENTITY.003
name: SLA-контракт
kind: SLA
type: entity
status: draft
created: 2026-02-16
trust:
  F: 3
  G: domain
  R: 1.0
epistemic_stage: established
related:
  - MP.ENTITY.001
tags: [sla, contract, delivery-time, breach, logistics]
---

# MP.ENTITY.003 — SLA-контракт

> Соглашение об уровне сервиса, определяющее допустимое время доставки посылки от склада до получателя.

## Summary

SLA-контракт — ключевой управляющий документ логистики маркетплейса. Определяет допустимое время доставки, условия breach, и метрики compliance. Каждая посылка (MP.ENTITY.001) привязана к одному SLA-контракту. Breach prediction выполняется ML-моделью (DP.SOTA.002).

## Типы SLA

| Тип | Канал | Время доставки | SLA-окно |
|-----|-------|---------------|----------|
| Express | Маркетплейс | 1 день | `at_warehouse` → `delivered` ≤ 24ч |
| Standard | B2B2C (post.teez.kz) | 1–3 дня | `at_warehouse` → `delivered` ≤ 72ч |

## Атрибуты

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `sla_id` | string | Уникальный идентификатор контракта |
| `sla_type` | enum | `express` / `standard` |
| `channel` | string | Канал продажи (маркетплейс, post.teez.kz) |
| `max_hours` | int | Максимальное время доставки в часах |
| `start_state` | enum | Состояние FSM, с которого стартует таймер |
| `end_state` | enum | Состояние FSM, при котором таймер останавливается |
| `penalty_rules` | object | Правила штрафов при breach |
| `effective_from` | date | Дата начала действия |
| `effective_to` | date | Дата окончания (null = бессрочный) |

## Механика SLA

### Таймер

1. **Старт**: посылка переходит в `at_warehouse`
2. **Стоп**: посылка переходит в `delivered`
3. **Deadline**: `created_at(at_warehouse) + max_hours`

### Breach

- **Breach** = `delivered_at > sla_deadline` или `delivered` не наступило
- **Near-breach** = оставшееся время < 20% от `max_hours`
- **Breach score** — вероятность breach, рассчитанная ML-моделью (DP.SOTA.002)

### Метрики compliance

| Метрика | Формула |
|---------|---------|
| SLA compliance rate | `delivered_on_time / total_parcels` |
| Average breach margin | `mean(sla_deadline - delivered_at)` |
| P95 delivery time | 95-й перцентиль времени доставки |

## Связанные документы

- [MP.ENTITY.001 — Посылка](MP.ENTITY.001-parcel.md) — каждая посылка привязана к SLA
- [DP.SOTA.002 — Calibrated ML SLA Breach Scorer](../../../PACK-digital-platform-marketplace/pack/digital-platform/06-sota/DP.SOTA.002-calibrated-ml-sla-breach-scorer.md) — предсказание breach
