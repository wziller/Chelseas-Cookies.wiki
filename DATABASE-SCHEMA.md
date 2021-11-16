![](https://github.com/wziller/Chelseas-Cookies/blob/77192e21892e74b41d056d5b25abff57b68ebe72/DB%20Schema.png)

| Table Users { |           |                           |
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
| }             |           |                           |

