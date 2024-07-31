||||
|-|-|-|
|`kind`|`string NotificationKind`|Тип уведомления|
|`orderId`|`string `|Идентификатор заказа|
|`location`|`string`|Ссылка на подключение к чату (только для `kind` `chat-join-request`)|

### string NotificationKind

|||
|-|-|
|`order-created`|Заказ создан|
|`order-reserved`|Предзаказ зарезервирован водителем|
|`order-changed`|Заказ изменен|
|`order-assigned`|Водитель назначен|
|`order-driver-delay`|Водитель опаздывает|
|`order-arrived`|Водитель подъехал|
|`order-executing`|Заказ выполняется|
|`order-unassigned`|Водитель снят|
|`order-completed`|Заказ завершен|
|`order-bonus`|Бонусы списаны или начислены|
|`order-cancelled`|Заказ отменен|
|`order-payed-waiting`|Начался период платного ожидания|
|`chat-join-request`|Приглашение в чат в связи с новым сообщением|
|`order-payment`|Выберите способ оплаты|
|`order-hold-failed`|Заморозка средств на карте не успешна, способ оплаты изменен на наличные|