
### Diagrama de la base de datos

Este es el diagrama de la base de datos del proyecto:

![diagrama](https://raw.githubusercontent.com/adrianjguerrero/ciph3t-test/refs/heads/master/docs/images/database-diagram.png)

generado con dbdiagram.io: https://dbdiagram.io/d/ciph3r-test-68599764f039ec6d36851360

codigo usable en el sitio web
```
Table users {
  id integer [primary key]
  name varchar
  email varchar
  password varchar
  email_verified_at timestamp
  remember_token varchar
  created_at timestamp
  updated_at timestamp
}

Table currencies {
  id integer [primary key]
  name varchar
  exchange_rate float
  created_at timestamp
  updated_at timestamp
}

Table products {
  id integer [primary key]
  name varchar
  description text
  price float
  currency_id integer [not null]
  tax_cost float
  manufacturing_cost float
  created_at timestamp
  updated_at timestamp
}

Table prices {
  id integer [primary key]
  product_id integer [not null]
  currency_id integer [not null]
  price float
  created_at timestamp
  updated_at timestamp
}

Ref products_currency: products.currency_id > currencies.id // many-to-one
Ref prices_product: prices.product_id > products.id // many-to-one
Ref prices_currency: prices.currency_id > currencies.id // many-to-one
```