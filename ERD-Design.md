# `ERD 설계`

```plaintext
[User]
- id: number (PK)
- username: string
- password: string

[Category]
- id: number (PK)
- name: string
- userId: number (FK, references User.id)

[Todo]
- id: number (PK)
- title: string
- description: string
- completed: boolean
- categoryId: number (FK, references Category.id)
```