# C4 Context - Система бронирования отеля

Диаграмма показывает границу системы, её пользователей и внешние системы, а также то, чем они обмениваются

```mermaid
flowchart TB
    guest["<b>Гость</b><br/>[Person]<br/>Ищет свободный номер,<br/>бронирует и оплачивает его"]
    staff["<b>Сотрудник отеля</b><br/>[Person]<br/>Ведёт номера отеля<br/>и просматривает брони"]

    subgraph boundary["Граница системы"]
        platform["<b>Система бронирования отеля</b><br/>[Software System]<br/>Поиск номеров, создание брони HOLD,<br/>подтверждение после оплаты.<br/>Единственный источник истины о занятости номеров"]
    end

    payment["<b>Платёжный шлюз</b><br/>[External System]<br/>Приём оплаты и возвраты"]
    notify["<b>Сервис уведомлений</b><br/>[External System]<br/>Отправка email/SMS"]

    guest -- "Ищет номера, нажимает «Забронировать»,<br/>получает HOLD (201) или отказ (409)<br/>[HTTPS]" --> platform
    staff -- "Управляет номерами, смотрит брони<br/>[HTTPS]" --> platform
    guest -- "Вводит данные карты<br/>[HTTPS redirect]" --> payment
    platform -- "Создаёт платёж, запрашивает возврат<br/>[HTTPS]" --> payment
    payment -- "Callback: платёж успешен / отклонён<br/>[HTTPS webhook]" --> platform
    platform -- "Отправить подтверждение брони<br/>[HTTPS]" --> notify
    notify -. "Письмо/SMS «Бронь подтверждена»<br/>[Email/SMS]" .-> guest

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#999,color:#fff,stroke:#6b6b6b
    class guest,staff person
    class platform system
    class payment,notify external
    style boundary fill:none,stroke:#444,stroke-dasharray: 5 5
```

## Пояснения

| Участник             | Объяснение                                                                                                                   |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Гость (×2)           | Оба гостя одновременно нажимают «Забронировать». Первый получает `HOLD` и переходит к оплате, второй получает `409 Conflict` |
| Система бронирования | Решает, кому достаётся номер. Решение принимается внутри системы (см. [C4 Container](02-c4-container.md))                    |
| Платёжный шлюз       | Участвует только у одного, кто получил HOLD. Второй гость до оплаты не доходит, тк получил статус `409 Conflict`             |
| Сервис уведомлений   | Отправляет подтверждение после `CONFIRMED`                                                                                   |
