# Завдання 3: звіт про регенерацію

## Що змінилося в DSL

В `payment_retry_fsm_v1.json` зі стану `Failed` був тільки один вихід:

```json
{ "from": "Failed", "event": "schedule_retry", "to": "RetryScheduled" }
```

У `payment_retry_fsm_v2.json` додали новий стан `ManualReview` і дві події — `send_to_review` та `approve`. З'явилися два нових переходи:

```json
{ "from": "Failed", "event": "send_to_review", "to": "ManualReview" }
{ "from": "ManualReview", "event": "approve", "to": "Processing" }
```

Ще додали заборонений перехід для перевірки:

```json
{ "from": "ManualReview", "event": "retry" }
```

## Які файли змінилися після регенерації

Порівнюючи `generated_before/` і `generated_after/`:

- `GeneratedPaymentRetryRuntime.cs`
  - в `TransitionMap` додався рядок для `("Failed", "send_to_review") -> "ManualReview"`;
  - в `TransitionMap` додався рядок для `("ManualReview", "approve") -> "Processing"`.
- `GeneratedPaymentRetryTests.cs`
  - в `ValidTransitionTests()` додався кейс `Failed + send_to_review = ManualReview`;
  - в `ValidTransitionTests()` додався кейс `ManualReview + approve = Processing`;
  - в `InvalidTransitionTests()` додався кейс `ManualReview + retry`.

## Чому змінилися саме ці файли

Причина — зміна в JSON DSL:

1. Сам по собі новий стан `ManualReview` жодної логіки не дає.
2. Нові переходи в DSL → нові рядки в `TransitionMap` рантайму.
3. Генератор тестів обходить всі `transitions`, тому для кожного нового автоматично генерується valid test-case.
4. В `invalidTransitions` додано `ManualReview + retry` → генератор додав invalid test-case.

Generated-файли вручну не чіпалися — всі зміни отримано повторним запуском CLI з `payment_retry_fsm_v2.json`.
