||||
|-|-|-|
|`kind`|`string NotificationKind`|Тип уведомления|
|`orderId`|`number`|Идентификатор заказа (для всех `kind`, кроме `chat-join-request`)|
|`location`|`string`|Ссылка на подключение к чату (только для `kind` `chat-join-request`)|

### string NotificationKind

|||
|-|-|
|`order-created`|Заказ создан|
|`order-changed`|Заказ изменен|
|`order-assigned`|Водитель назначен|
|`order-driver-delay`|Водитель опаздывает|
|`order-driver-arrived`|Водитель подъехал|
|`order-executing`|Заказ выполняется|
|`order-unassigned`|Водитель снят|
|`order-completed`|Заказ завершен|
|`order-bonus-deposit`|Бонусы начислены|
|`order-bonus-withdrawal`|Бонусы списаны|
|`order-cancelled`|Заказ отменен|
|`order-payed-waiting`|Начался период платного ожидания|
|`chat-join-request`|Приглашение в чат в связи с новым сообщением|