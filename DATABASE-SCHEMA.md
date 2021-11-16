![](https://github.com/wziller/Chelseas-Cookies/blob/77192e21892e74b41d056d5b25abff57b68ebe72/DB%20Schema.png)

| Users         | data types| constraints               |
|---------------|-----------|---------------------------|
| id            | integer   | [pk, increment, not null] |
| firstName     | varchar   | [not null]                |
| lastName      | varchar   | [not null]                |
| email         | email     | [not null, unique]        |
| password      | password  | [not null]                |
| phone         | integer   | [not null]                |
| orders        | orders    |                           |
| reviews       | reviews   |                           |
| administrator | boolean   | [not null]                |
| created_at    | timestamp |                           |
| updated_at    | timestamp |                           |

Ref: "Users"."id" < "Reviews"."user_id"

Ref: "Users"."id" < "Orders"."id"

| Orders                             | data types | constraints               |
|------------------------------------|------------|---------------------------|
| id                                 | integer    | [pk, increment, not null] |
| user_id                            | integer    | [not null]                |
| details                            | integer    | [not null]                |
| delivery_date                      | timestamp  | [not null]                |
| delivery_address                   | text       | [not null]                |
| complete boolean                   | boolean    |                           |
| created_at                         | timestamp  |                           |
| updated_at                         | timestamp  |                           |

Ref: "Order_Details"."order_id" > "Orders"."id"

Ref: "Order_Details"."product_id" > "Products"."id"

| Products    | Data Types | Constraints               |
|-------------|------------|---------------------------|
| id          | integer    | [pk, increment, not null] |
| name        | text       | [not null]                |
| description | text       | [not null]                |
| category    | text       | [not null]                |
| price       | integer    | [not null]                |
| created_at  | timestamp  | [not null]                |
| updated_at  | timestamp  | [not null]                |

| Order_Details                   | Data Types | Constraints               |
|---------------------------------|------------|---------------------------|
| id                              | integer    | [pk, increment, not null] |
| order_id integer [not null]     | integer    | [not null]                |
| product_id integer [not null]   | integer    | [not null]                |
| quantity integer [not null]     | integer    | [not null]                |
| price integer [not null]        | integer    | [not null]                |
| created_at timestamp [not null] | timestamp  | [not null]                |
| updated_at timestamp [not null] | timestamp  | [not null]                |

| Reviews    | Data Types | Constraints               |
|------------|------------|---------------------------|
| id         | integer    | [pk, increment, not null] |
| user_id    | integer    | [not null]                |
| product_id | integer    | [not null]                |
| content    | text       | [not null]                |
| rating     | integer    | [not null]                |
| created_at | timestamp  | [not null]                |
| updated_at | timestamp  | [not null]                |


| Gallery    | Data Types | Constraints               |
|------------|------------|---------------------------|
| id         | integer    | [pk, increment, not null] |
| product_id | integer    | [not null]                |
| image text | text       | [not null]                |
| created_at | timestamp  | [not null]                |
| updated_at | timestamp  | [not null]                |

| Product_Categories | Data Types | Constraints               |
|--------------------|------------|---------------------------|
| id                 | integer    | [pk, increment, not null] |
| product_id         | integer    |                           |
| category           | text       |                           |

| Custom_Orders                      | Data Types | Constraints              |
|------------------------------------|------------|--------------------------|
| id integer                         | integer    | [pk, increment not null] |
| user_id integer [not null]         | integer    | [not null]               |
| description text [not null]        | text       | [not null]               |
| options integer [not null]         | integer    | [not null]               |
| delivery_date timestamp [not null] | timestamp  | [not null]               |
| delivery_address text [not null]   | text       | [not null]               |
| suggestion_images text             | text       | [not null]               |
| created_at timestamp               | timestamp  |                          |
| updated_at timestamp               | timestamp  |                          |

| Custom_Options | Data Types | Constraint                |
|----------------|------------|---------------------------|
| id             | integer    | [pk, increment, not null] |
| type_id        | text       |                           |
| color_ids      | integer    |                           |
| gold boolean   | boolean    | [not null]                |
| logo boolean   | boolean    | [not null]                |
| custom_shape   | boolean    | [not null]                |
| air_brushing   | boolean    | [not null]                |
| logo_image     | text       |                           |

| Colors     | Data Types | Constraints               |
|------------|------------|---------------------------|
| id         | integer    | [pk, increment, not null] |
| name       | text       | [not null]                |
| extra_cost | integer    | [not null]                |


| Types       | Data Types | Constraits                |
|-------------|------------|---------------------------|
| id          | integer    | [pk, increment, not null] |
| name        | text       | [not null]                |
| description | text       | [not null]                |
| extra_cost  | integer    | [not null]                |