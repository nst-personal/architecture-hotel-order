# ERD - данные бронирования

Диаграмма показывает сущности, ключи и ограничения

```mermaid
erDiagram
    ROOM ||--o{ BOOKING : "бронируется в"
    GUEST ||--o{ BOOKING : "создаёт"
    BOOKING ||--o{ PAYMENT : "оплачивается"

    ROOM {
        uuid id PK
        text number UK "№305"
        text category "Стандарт, Люкс"
        numeric price_per_night
    }

    GUEST {
        uuid id PK
        text email UK
        text full_name
        text phone
    }

    BOOKING {
        uuid id PK
        uuid room_id FK "EXCLUDE: room_id ="
        uuid guest_id FK
        date check_in "CHECK check_in < check_out, EXCLUDE: даты пересекаются"
        date check_out "EXCLUDE: даты пересекаются"
        text status "HOLD, CONFIRMED, EXPIRED, CANCELLED"
        timestamptz hold_expires_at "NOT NULL при HOLD"
        timestamptz created_at
    }

    PAYMENT {
        uuid id PK
        uuid booking_id FK
        text provider_payment_id UK "id в платёжном шлюзе, идемпотентность callback"
        numeric amount
        text status "PENDING, SUCCEEDED, FAILED, REFUNDED"
        timestamptz updated_at
    }
```

## Главное правило и механизм

> **У одного номера не может быть двух активных броней (**`HOLD` **или** `CONFIRMED`**) с пересекающимися датами.**

Правило обеспечивает **сама база данных** через exclusion constraint на таблице `booking`:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE booking (
    id               uuid PRIMARY KEY,
    room_id          uuid NOT NULL REFERENCES room(id),
    guest_id         uuid NOT NULL REFERENCES guest(id),
    check_in         date NOT NULL,
    check_out        date NOT NULL,
    status           text NOT NULL CHECK (status IN ('HOLD', 'CONFIRMED', 'EXPIRED', 'CANCELLED')),
    hold_expires_at  timestamptz,
    created_at       timestamptz NOT NULL DEFAULT now(),

    CHECK (check_in < check_out),
    CHECK (status <> 'HOLD' OR hold_expires_at IS NOT NULL),

    CONSTRAINT booking_no_overlap
        EXCLUDE USING gist (
            room_id WITH =,
            daterange(check_in, check_out, '[)') WITH &&
        )
        WHERE (status IN ('HOLD', 'CONFIRMED'))
);
```

`booking_no_overlap`: нельзя иметь две строки, у которых `room_id` **равен** (`=`), а периоды `[check_in, check_out)` **пересекаются** (`&&`), если обе строки в статусе `HOLD` или `CONFIRMED`

`daterange(check_in, check_out, '[)')` склеивает две даты в отрезок прямо внутри ограничения: оператор `&&` работает только с отрезками

## Как будет работать

Оба гостя выполняют `INSERT`. PostgreSQL проверяет exclusion constraint через GiST-индекс в момент вставки:

1. Строка Гостя А вставляется
2. Вставка Гостя Б находит в индексе пересекающуюся строку А. Пока транзакция А не завершена, Б **ждёт**
3. А делает `COMMIT`, и Б получает ошибку `23P01 exclusion_violation`. Если бы А сделала `ROLLBACK`, вставка Б прошла бы

Статусы и переходы между ними описаны в [FSM](05-fsm.md).
