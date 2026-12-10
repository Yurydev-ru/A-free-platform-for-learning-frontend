---
description: >-
  Создание server/api endpoints, обработка запросов, HTTP-методы, валидация тела
  и ошибки.
---

# Серверная часть: Nitro и API routes

## Цель урока

Создавать серверные endpoint в Nuxt, правильно обрабатывать HTTP-запросы и валидировать данные до бизнес-операций.

## 1. Nitro и server/api

Nuxt использует Nitro как серверный runtime. Файлы в **server/api** превращаются в API-маршруты:

```
server/api/
├── products/
│   ├── index.get.ts
│   ├── index.post.ts
│   └── [id].get.ts
└── health.get.ts
```

Метод в имени файла ограничивает HTTP-метод. Например, **index.get.ts** обрабатывает GET-запросы.

## 2. GET endpoint

```ts
// server/api/products/index.get.ts
interface Product {
  id: string
  title: string
  price: number
}

export default defineEventHandler((): Product[] => {
  return [
    { id: 'coffee', title: 'Кофе', price: 180 },
    { id: 'tea', title: 'Чай', price: 140 }
  ]
})
```

Внутренний API можно вызывать через **useFetch('/api/products')**.

## 3. Параметры маршрута

```ts
// server/api/products/[id].get.ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')

  if (!id) {
    throw createError({
      statusCode: 400,
      statusMessage: 'Product id is required'
    })
  }

  return { id }
})
```

Не доверяйте параметрам URL. Проверяйте формат, существование ресурса и права пользователя.

## 4. Чтение query и body

```ts
// server/api/products/index.get.ts
export default defineEventHandler((event) => {
  const query = getQuery(event)
  const search = typeof query.search === 'string' ? query.search : ''

  return { search }
})
```

Для POST/PUT/PATCH используйте **readBody**:

```ts
const body: unknown = await readBody(event)
```

Не считайте generic или аннотацию типа проверкой входящего JSON. Входное тело нужно валидировать runtime-схемой или type guard.

## 5. Валидация и ошибки

Пример простой проверки:

```ts
interface CreateProductInput {
  title: string
  price: number
}

function isCreateProductInput(value: unknown): value is CreateProductInput {
  if (typeof value !== 'object' || value === null) return false

  return (
    'title' in value &&
    typeof value.title === 'string' &&
    'price' in value &&
    typeof value.price === 'number' &&
    value.price >= 0
  )
}
```

Использование:

```ts
// server/api/products/index.post.ts
export default defineEventHandler(async (event) => {
  const body: unknown = await readBody(event)

  if (!isCreateProductInput(body)) {
    throw createError({
      statusCode: 400,
      statusMessage: 'Invalid product payload'
    })
  }

  // Здесь выполняется бизнес-операция и сохранение.
  return { created: true }
})
```

В реальном проекте вынесите schema в общий модуль, если она нужна на сервере и клиенте, и используйте библиотеку runtime-валидации для сложных контрактов.

## 6. Статусы и обработка ошибок

Возвращайте подходящие HTTP-статусы:

* 200 — успешный запрос;
* 201 — ресурс создан;
* 400 — некорректные данные;
* 401 — не выполнена аутентификация;
* 403 — недостаточно прав;
* 404 — ресурс не найден;
* 500 — внутренняя ошибка сервера.

Не отправляйте клиенту stack trace, секреты и внутренние детали инфраструктуры.

## 7. Безопасность endpoint

* Валидируйте все входные данные.
* Проверяйте аутентификацию и авторизацию на сервере.
* Ограничивайте объём и частоту запросов, если это необходимо.
* Не доверяйте ID и ролям, переданным клиентом.
* Используйте параметризованные запросы к базе данных.
* Не возвращайте приватные поля модели.

## Практика

1. Создайте GET /api/products.
2. Добавьте GET /api/products/:id.
3. Реализуйте POST /api/products с runtime-проверкой тела.
4. Возвращайте корректные статусы и сообщения ошибок.
5. Проверьте endpoint через DevTools или HTTP-клиент.

## Частые ошибки

* Считать TypeScript-тип в readBody валидацией.
* Не проверять HTTP-метод и входные параметры.
* Возвращать внутренние ошибки и stack trace.
* Проверять права только в UI.
* Хранить бизнес-логику и SQL в компоненте.

## Контрольные вопросы

1. Что делает Nitro?
2. Как имя файла задаёт HTTP-метод?
3. Для чего нужны getQuery и readBody?
4. Почему сервер должен валидировать body?
5. Чем 401 отличается от 403?

## Чек-лист

* [ ] Создаю server/api routes.
* [ ] Читаю параметры маршрута, query и body.
* [ ] Валидирую входящие данные.
* [ ] Возвращаю подходящие статусы.
* [ ] Проверяю права доступа на сервере.
