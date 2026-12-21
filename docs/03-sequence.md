# Sequence - Два гостя бронируют последний номер

Номер №305 свободен на 10-12 января. Гость А и Гость Б одновременно нажимают «Забронировать»

## 1. Гонка за номер

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    actor B as Гость Б
    participant Web as Guest Web App
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)

    Note over A,DB: 21:30 - оба гостя видят №305 свободным на 10-12 января

    rect rgba(46, 160, 67, 0.25)
        A->>Web: 00.000 [А] Нажимает «Забронировать»
        Web->>API: 00.005 [А] POST /bookings {room 305, 10.01-12.01}
    end

    rect rgba(220, 53, 69, 0.25)
        B->>Web: 00.000 [Б] Нажимает «Забронировать» - в ту же секунду
        Web->>API: 00.005 [Б] POST /bookings {room 305, 10.01-12.01}
    end

    Note over A,DB: Оба запроса пришли в Booking API одновременно. Кто победит, решит только БД

    rect rgba(46, 160, 67, 0.25)
        API->>DB: 00.010 [А] BEGIN, INSERT booking(room 305, 10.01-12.01, HOLD)
        DB-->>API: 00.011 [А] Строка вставлена, но ещё не зафиксирована
    end

    rect rgba(220, 53, 69, 0.25)
        API->>DB: 00.010 [Б] BEGIN, INSERT booking(room 305, 10.01-12.01, HOLD)
        Note over DB: [Б] Ограничение видит пересечение со строкой А.<br/>Вставка Б ЖДЁТ, чем закончится транзакция А
    end

    rect rgba(46, 160, 67, 0.25)
        API->>DB: 00.015 [А] COMMIT
        Note over DB:  МОМЕНТ ЗАКРЕПЛЕНИЯ<br/>Бронь А (HOLD) зафиксирована, №305 занят за Гостем А
    end

    rect rgba(220, 53, 69, 0.25)
        DB-->>API: 00.016 [Б] ОШИБКА 23P01: пересечение с бронью А
        API->>DB: 00.017 [Б] ROLLBACK - для Гостя Б в БД ничего не записано
    end

    rect rgba(46, 160, 67, 0.25)
        API-->>Web: 00.020 [А] 201 Created {booking_id, HOLD, оплатить до 21:45}
        Web-->>A: «Номер закреплён за вами на 15 минут. Перейдите к оплате»
    end

    rect rgba(220, 53, 69, 0.25)
        API-->>Web: 00.020 [Б] 409 Conflict {code ROOM_ALREADY_BOOKED}
        Web-->>B: «Этот номер только что забронировал другой гость.<br/>Свободных номеров на выбранные даты нет - попробуйте другие даты»
        Note over API: Лог + метрика booking_conflict_total
    end
```

Оба запроса проходят через один и тот же exclusion constraint в одной БД. PostgreSQL проверяет его по индексу и не даёт закоммитить две пересекающиеся строки. Если транзакция Гостя А ещё не завершена, вставка Гостя Б ждёт её исхода:

- Транзакция А зафиксирована (`COMMIT`) - Б получает `23P01`
- Транзакция А откатилась - вставка Б проходит, и номер достаётся Гостю Б

Успешной будет одна бронь. Порядок прихода запросов в API значения не имеет: победителя определяет тот, чья вставка в БД прошла первой

## 2. Что происходит с бронью того, кто получил номер - Гость А

### 2.1. Гость А переходит к оплате

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    participant Web as Guest Web App
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)
    participant Pay as Платёжный шлюз

    A->>Web: «Оплатить»
    Web->>API: POST /bookings/{id}/payment
    API->>DB: INSERT payment(booking_id, PENDING)
    API->>Pay: Создать платёж (сумма, booking_id)
    Pay-->>API: payment_url
    API-->>Web: 200 {payment_url}
    Web-->>A: Редирект на страницу оплаты
    A->>Pay: Вводит данные карты
```

### 2.2. Оплата прошла, пока бронь ещё в HOLD (в пределах 15 минут)

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)
    participant Pay as Платёжный шлюз
    participant N as Сервис уведомлений

    Pay->>API: Callback: SUCCEEDED
    API->>DB: UPDATE booking SET status=CONFIRMED WHERE id=? AND status=HOLD
    DB-->>API: 1 строка обновлена
    API->>DB: UPDATE payment SET status=SUCCEEDED
    Note over DB: Бронь CONFIRMED, №305 за Гостем А
    API->>N: Отправить подтверждение
    N-->>A: «Бронь подтверждена»
```

### 2.3. Платёж отклонён

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    participant Web as Guest Web App
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)
    participant Pay as Платёжный шлюз

    Pay->>API: Callback: FAILED
    API->>DB: UPDATE booking SET status=CANCELLED WHERE id=? AND status=HOLD
    API->>DB: UPDATE payment SET status=FAILED
    Note over DB: Бронь CANCELLED, №305 снова свободен
    Web->>API: GET /bookings/{id} (опрос статуса)
    API-->>Web: {status CANCELLED}
    Web-->>A: «Оплата не прошла, бронь отменена»
```

### 2.4. Гость не оплатил за 15 минут

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    participant Web as Guest Web App
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)
    participant W as Hold Expiry Worker

    W->>DB: Раз в минуту: UPDATE booking SET status=EXPIRED WHERE status=HOLD AND hold_expires_at < now()
    Note over DB: Бронь EXPIRED, №305 снова свободен (с задержкой до 1 минуты)
    Web->>API: GET /bookings/{id} (опрос статуса)
    API-->>Web: {status EXPIRED}
    Web-->>A: «Время брони истекло»
```

### 2.5. Гость оплатил, но уже после истечения брони

```mermaid
sequenceDiagram
    autonumber
    actor A as Гость А
    participant API as Booking API
    participant DB as Booking DB (PostgreSQL)
    participant Pay as Платёжный шлюз
    participant N as Сервис уведомлений

    Note over DB: Бронь уже EXPIRED
    Pay->>API: Callback: SUCCEEDED
    API->>DB: UPDATE booking SET status=CONFIRMED WHERE id=? AND status=HOLD
    DB-->>API: 0 строк обновлено - бронь уже не HOLD
    API->>Pay: Запрос возврата
    API->>DB: UPDATE payment SET status=REFUNDED
    API->>N: Уведомить о возврате
    N-->>A: «Время брони истекло, деньги возвращены»
```
