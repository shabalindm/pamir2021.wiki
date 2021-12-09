### Создание и оплата заказа анонимного пользователя

Создание и оплата заказа осуществляются на странице `/shopcart/` из javascript кода.

Процесс состоит из следующих этапов: 
1. Ajax запросы на бэк сайта для создания заказа и транзакции. **(схема 1)**
1. Создание банковского фрейма.
1. После заполнения данных в банковском фрейме осуществляется редирект внутри банковского фрейма на страницу `/payment/return/{payment_way}/?order_id={order_id}`. На этой странице ajax запросами на бэк сайт пингуется статус оплаты.
1. Редирект:
    1. В случае полечения финального статуса оплаты осуществляется редирект на страницу `/order/complete/{order_id}`
    1. В случае, если не успели получить финальный статус за определенное время (Определеяется в конфиге сайта `paymentStatusWaitSeconds`) редирект в личный кабинет `/private/`

Реальный заказ в базисе происходит на этапе обработки транзакции payments/proceed-queue, в методе createBasisOrderFromSession()

#### Схема 1
```plantuml
@startuml
participant Frontend
participant Backend
participant Paybox
' participant Ticketsale
participant paybox_db
' participant uat_db

Frontend -> Backend: POST /createAnonymousOrder \nOrderController::actionCreateSessionOrder
note right
Получение или создание
пользователя через SG
end note
activate Backend

Backend -> Paybox: PUT /sessionorder \n\app\controllers\SessionorderController::actionIndex
activate Paybox
Paybox -> paybox_db: pbox_session_order_add \n@json=%s, @amount=%f, @client_id=%d
Paybox <-- paybox_db: sessOrderId
Backend <-- Paybox
deactivate Paybox

Backend -> Paybox: PUT /options \n\app\controllers\OptionsController::actionIndex
activate Paybox
Paybox -> paybox_db: pbox_order_options_add \n@order_id=%s, @client_id=%d, \n@delivery_method=%s, @payment_method=%s, \n@app_reqid=%s, @resource=%s, \n@success_redirect=%s, @fail_redirect=%s, \n@payment_merchant=%s
Backend <-- Paybox
deactivate Paybox

Backend -> Paybox: GET /payment/startpayurl/?id={orderId}&defaultWay={way} \n\app\controllers\PaymentController::actionStartpayurl
note left
Url формируется в зависимости от типа
платежа: для apple pay и google pay
в paybox не ходим
end note
activate Paybox
Paybox -> paybox_db: pbox_order_options_view
note left
Получаем свойства заказа pbox_order_options_view
По payment_method, resource получаем paymentWay
оплаты из конфигов сайта. Из paymentWay получаем
ссылку на оплату
end note
Paybox <-- paybox_db
Backend <-- Paybox
deactivate Paybox

Frontend <-- Backend: json, содержащий url для оплаты.
deactivate Backend


Frontend -> Backend: POST /payment/pay/{way}/{orderId}/{redirectUrl}
activate Backend

Backend -> Paybox: GET /options?id={orderId}
activate Paybox
Paybox -> paybox_db: pbox_order_options_view
Paybox <-- paybox_db
Backend <-- Paybox
note left
Если тип платежа = бонусы, проверяем достаточно
ли баллов для оплаты в order_bonus_pay_view
end note
deactivate Paybox

Backend -> Paybox: POST /options
note left
Если в опциях заказа не указан тип платежной
карты - дозаписываем эту инфу в опции
end note
activate Paybox
Paybox -> paybox_db: pbox_order_options_update
Backend <-- Paybox
deactivate Paybox

alt if (delivery_method == 'giftcard')
    Backend -> Paybox: PUT /transactions/giftcard
    ' activate Paybox
    ' Paybox -> paybox_db: pbox_order_options_update
    Backend <-- Paybox
    ' deactivate Paybox
else elseif (payment_method == 'mts_cashback')
    Backend -> Paybox: POST /transactions/beginmtscashback
    ' activate Paybox
    ' Paybox -> paybox_db: pbox_order_options_update
    Backend <-- Paybox
    ' deactivate Paybox
else else
    Backend -> Paybox: PUT /transactions \n\app\controllers\TransactionsController::actionIndex
    ' activate Paybox
    ' Paybox -> paybox_db: pbox_order_options_update
    Backend <-- Paybox
    ' deactivate Paybox
end

Backend <-- Paybox
Frontend <-- Backend

deactivate Backend
@enduml
```
