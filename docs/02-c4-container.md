# C4 Container - Система бронирования отеля

Диаграмма показывает приложения и хранилища внутри системы и то, какая часть отвечает за действия и данные, важные в сценарии «Два гостя бронируют последний номер»

```mermaid
flowchart TB
    guest["<b>Гость</b><br/>[Person]<br/>Бронирует номер"]
    staff["<b>Сотрудник отеля</b><br/>[Person]<br/>Ведёт номера"]

    subgraph platform["Система бронирования отеля"]
        web["<b>Guest Web App</b><br/>[Container: SPA, React]<br/>Поиск, кнопка «Забронировать»,<br/>показ 201 / 409, переход к оплате"]
        admin["<b>Hotel Admin App</b><br/>[Container: SPA, React]<br/>Управление номерами,<br/>просмотр броней"]
        api["<b>Booking API</b><br/>[Container: модульный монолит, Java/Spring]<br/>Модули Search, Booking, Payment.<br/>Создаёт бронь HOLD. Если БД отклонила бронь<br/>(ошибка 23P01: номер уже занят),<br/>отвечает гостю 409 Conflict.<br/>Принимает callback оплаты"]
        worker["<b>Hold Expiry Worker</b><br/>[Container: cron раз в минуту]<br/>Переводит просроченные HOLD в EXPIRED"]
        db[("<b>Booking DB</b><br/>[Container: PostgreSQL + btree_gist]<br/>Номера, брони, платежи.<br/><b>Exclusion constraint запрещает<br/>пересекающиеся брони одного номера</b>")]
    end

    payment["<b>Платёжный шлюз</b><br/>[External System]<br/>Оплата и возвраты"]
    notify["<b>Сервис уведомлений</b><br/>[External System]<br/>Email/SMS"]

    guest -- "Ищет номер, бронирует,<br/>оплачивает, отменяет<br/>[HTTPS]" --> web
    staff -- "Управляет номерами<br/>[HTTPS]" --> admin
    web -- "POST /bookings {room_id, check_in, check_out}<br/>ответ 201 HOLD / 409 Conflict,<br/>POST /bookings/{id}/payment,<br/>GET /bookings/{id} (статус),<br/>POST /bookings/{id}/cancel<br/>[HTTPS]" --> api
    admin -- "CRUD номеров, список броней<br/>[HTTPS]" --> api
    api -- "INSERT booking HOLD,<br/>UPDATE HOLD -> CONFIRMED / CANCELLED<br/>[SQL, транзакция]" --> db
    db -. "OK или ошибка 23P01<br/>(пересечение с чужой бронью)" .-> api
    worker -- "UPDATE HOLD -> EXPIRED,<br/>где hold_expires_at #lt; now()<br/>[SQL]" --> db
    api -- "Создать платёж / возврат<br/>[HTTPS/REST]" --> payment
    payment -- "Callback: успех / отказ<br/>[HTTPS webhook]" --> api
    api -- "Отправить подтверждение<br/>или уведомление о возврате<br/>[HTTPS/REST]" --> notify

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2e6295
    classDef critical fill:#1168bd,color:#fff,stroke:#d9480f,stroke-width:3px
    classDef external fill:#999,color:#fff,stroke:#6b6b6b
    class guest,staff person
    class web,admin,worker container
    class api,db critical
    class payment,notify external
    style platform fill:none,stroke:#444,stroke-dasharray: 5 5
```

## Коды на диаграмме

| Код            | Где возникает                | Что означает                                                                                                                                                                                 |
| -------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `23P01`        | Ответ PostgreSQL на `INSERT` | Код ошибки `exclusion_violation`: вставляемая бронь пересекается по датам с уже существующей активной бронью того же номера, и exclusion constraint её отклонил. Те номер уже зарезервирован |
| `201 Created`  | Ответ Booking API гостю      | Бронь создана в статусе `HOLD`, номер закреплён за гостем на 15 минут                                                                                                                        |
| `409 Conflict` | Ответ Booking API гостю      | Бронь не создана, потому что номер уже занят. Booking API отвечает так, когда получает от БД ошибку `23P01`                                                                                  |

Booking API не показывает гостю `23P01` - превращает его в HTTP-ответ `409` с текстом «Этот номер только что забронировал другой гость»

## Кто за что отвечает в сценарии

| Контейнер          | Ответственность                                                                                                                                                                | Владеет данными?                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| Guest Web App      | Показывает гостю результат: переход к оплате (`201`) или сообщение «номер уже забронирован» (`409`). Ничего не решает                                                          | -                                                                         |
| Booking API        | Открывает транзакцию, делает `INSERT` брони в статусе `HOLD`, переводит ошибку БД `23P01 exclusion_violation` в `409 Conflict`, обрабатывает callback оплаты условным `UPDATE` | - (не сохраняет состояние, поэтому можно запускать несколько экземпляров) |
| Hold Expiry Worker | Освобождает номера неоплаченных броней: `HOLD -> EXPIRED`                                                                                                                      | -                                                                         |
| **Booking DB**     | **Принимает решение, кому достаётся номер.** Exclusion constraint атомарно проверяется при `INSERT`                                                                            | `room`, `booking`, `payment`                                              |

Решение принимает только вставка в Booking DB
