# `ERD 설계`

> https://dbdiagram.io/

<img width="837" alt="image" src="https://github.com/programmers-kdt-full-stack-3rd/todo-goal-tracker/assets/42997924/2d2d9529-44cb-4b38-aa2f-e18934c6ce71">


```plaintext
Table users {
  id integer [primary key]
  username varchar
  password varchar
}

Table categories {
  id integer [primary key]
  name varchar
  user_id integer
}

Table todos {
  id integer [primary key]
  title varchar
  description varchar
  completed boolean
  category_id integer
}

Ref: categories.user_id > users.id // many-to-one
Ref: todos.category_id > categories.id // many-to-one
```