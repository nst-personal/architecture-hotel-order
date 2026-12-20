# FSM - жизненный цикл брони

Диаграмма показывает состояния брони и условия переходов

```mermaid
stateDiagram-v2
    state insert_check <<choice>>

    [*] --> insert_check : POST /bookings, INSERT в Booking DB
    insert_check --> HOLD : exclusion constraint пройден
    insert_check --> [*] : 23P01, бронь не создана, гостю 409

    HOLD --> CONFIRMED : callback SUCCEEDED и бронь ещё в HOLD
    HOLD --> CANCELLED : callback FAILED или гость отменил
    HOLD --> EXPIRED : Worker, hold_expires_at < now()

    CONFIRMED --> CANCELLED : отмена гостем или отелем, возврат денег

    EXPIRED --> [*]
    CANCELLED --> [*]
    CONFIRMED --> [*] : гость выехал

    note right of HOLD : Номер ЗАНЯТ (15 минут)
    note right of CONFIRMED : Номер ЗАНЯТ
    note left of EXPIRED : Номер свободен
    note left of CANCELLED : Номер свободен
```

## Состояния

| Состояние   | Номер занят? | Смысл                                              |
| ----------- | ------------ | -------------------------------------------------- |
| `HOLD`      | **Да**       | Номер закреплён за гостем на 15 минут, идёт оплата |
| `CONFIRMED` | **Да**       | Оплачено, бронь окончательная                      |
| `EXPIRED`   | Нет          | Гость не оплатил за 15 минут                       |
| `CANCELLED` | Нет          | Платёж отклонён или бронь отменена                 |

## Переходы и как они защищены

| Переход                  | Кто выполняет                    | SQL                                                                             | Защита от гонки                                                                                                      |
| ------------------------ | -------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `HOLD`                   | Booking API                      | `INSERT … status='HOLD'`                                                        | Exclusion constraint: из двух одновременных вставок проходит одна                                                    |
| `HOLD -> CONFIRMED`      | Booking API                      | `UPDATE … SET status='CONFIRMED' WHERE id=? AND status='HOLD'`                  | Условие `status='HOLD'`: если worker уже перевёл бронь в `EXPIRED`, обновится 0 строк, и API запускает возврат денег |
| `HOLD -> CANCELLED`      | Booking API                      | `UPDATE … WHERE id=? AND status='HOLD'`                                         | То же условие                                                                                                        |
| `HOLD -> EXPIRED`        | Hold Expiry Worker, раз в минуту | `UPDATE … SET status='EXPIRED' WHERE status='HOLD' AND hold_expires_at < now()` | Условие `status='HOLD'`: уже подтверждённую бронь worker не трогает                                                  |
| `CONFIRMED -> CANCELLED` | Booking API                      | `UPDATE … WHERE id=? AND status='CONFIRMED'`                                    | Условие по текущему статусу                                                                                          |

Обратных переходов из `EXPIRED` и `CANCELLED` нет
