# E-Commerce Platform

(основано на реальных событиях)

## Предыстория

![img.png](./docs/img/img.png)

- **Cart** — управление корзиной пользователя
- **Logistics and Order Management System (LOMS)** — логистика и управление заказами


Изначально пользователь добавляет товары в корзину:

![img_1.png](./docs/img/img_1.png)

Важно, что при добавлении товара проверяются его существование и наличие на складе:

![img_2.png](./docs/img/img_2.png)

Далее пользователь переходит к оплате:

![img_3.png](./docs/img/img_3.png)

Заказ можно оплатить или отменить:

![img_4.png](./docs/img/img_4.png)

Оплата:
![img_5.png](./docs/img/img_5.png)

Отмена:
![img_6.png](./docs/img/img_6.png)


## Описание

Добавление товара в корзину:

![cart-item-add.png](./docs/img/cart-item-add.png)

Просмотр корзины

![cart-list.png](./docs/img/cart-list.png)

Создание заказа

cart:

![cart-checkout.png](./docs/img/cart-checkout.png)

loms:

![loms-order-create.png](./docs/img/loms-order-create.png)

Оплата заказа:

![loms-order-pay.png](./docs/img/loms-order-pay.png)

Отмена заказа:

![loms-order-cancel.png](./docs/img/loms-order-cancel.png)

## Proto

- [cart.proto](./cart/api/v1/cart.proto) — контракт для работы с корзиной
- [product.proto](./loms/api/product/v1/product.proto) — контракт для работы с продуктами (проверка существования продукта, добавление)
- [stocks.proto](./loms/api/stocks/v1/stocks.proto)  — контракт для получения информации об остатках и управления резервами товаров
- [loms.proto](./loms/api/loms/v1/loms.proto)  — контракт для работы с заказами
