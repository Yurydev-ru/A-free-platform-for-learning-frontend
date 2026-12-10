---
description: >-
  Типизируем аргументы и возвращаемые значения, callbacks, перегрузки,
  ограничения и generic-функции.
---

# Функции и generics

## 1. Параметры и возвращаемое значение

```ts
function calculateTotal(price: number, quantity: number): number {
  return price * quantity
}
```

Если тип возвращаемого значения легко выводится, аннотацию можно опустить. Для публичных функций и сложной бизнес-логики явный return type часто повышает читаемость и фиксирует контракт.

## 2. Необязательные и значения по умолчанию

```ts
function greet(name: string, prefix = 'Привет'): string {
  return prefix + ', ' + name
}

function search(query: string, limit?: number): void {
  console.log(query, limit)
}
```

Параметр с ? может быть undefined. Параметр со значением по умолчанию имеет выводимый тип без undefined для вызова внутри функции.

## 3. Rest-параметры и callbacks

```ts
function average(...values: number[]): number {
  if (values.length === 0) return 0

  const total = values.reduce((sum, value) => sum + value, 0)
  return total / values.length
}

type Formatter = (value: number, digits?: number) => string

const formatPrice: Formatter = (value, digits = 2) => {
  return value.toFixed(digits)
}
```

Функциональные типы полезны для callback-параметров и composables, которые принимают обработчики.

## 4. Function type и void

```ts
type ClickHandler = (event: MouseEvent) => void
```

void означает, что вызывающая сторона не должна использовать возвращаемое значение. Функция с возвращаемым значением может быть совместима с callback-типом void, потому что результат обработчика часто намеренно игнорируется.

## 5. Перегрузки функций

Перегрузка описывает несколько допустимых сигнатур одной реализации:

```ts
function normalize(value: string): string
function normalize(value: number): number
function normalize(value: string | number): string | number {
  if (typeof value === 'string') {
    return value.trim().toLowerCase()
  }

  return Math.round(value)
}
```

Реализация должна быть совместима со всеми объявленными перегрузками. Не добавляйте перегрузки, если обычный union и narrowing читаются проще.

## 6. Generic-функции

Generic позволяет сохранить связь между входным и выходным типом, не теряя информацию:

```ts
function identity<T>(value: T): T {
  return value
}

const text = identity('hello')
const count = identity(42)
```

TypeScript выводит T из аргумента. Можно передать его явно, но обычно inference предпочтительнее.

## 7. Generic для массивов

```ts
function firstItem<T>(items: readonly T[]): T | undefined {
  return items[0]
}

const firstName = firstItem(['Анна', 'Иван'])
const firstPrice = firstItem([120, 250])
```

Одна функция работает с разными типами, сохраняя информацию о результате.

## 8. Ограничения generics

extends задаёт минимальные требования к T:

```ts
function getLength<T extends { length: number }>(value: T): number {
  return value.length
}

getLength('TypeScript')
getLength([1, 2, 3])
```

Ограничение позволяет работать только с теми свойствами, которые гарантированы контрактом.

## 9. keyof и generics

```ts
function getProperty<T, K extends keyof T>(object: T, key: K): T[K] {
  return object[key]
}

const product = { id: 1, title: 'Кофе', price: 180 }
const price = getProperty(product, 'price')
```

K ограничен ключами T, а T\[K] означает тип значения выбранного свойства. Попытка обратиться к несуществующему ключу вызывает ошибку.

## 10. Generic-типы и API-обёртки

```ts
type ApiResponse<T> = {
  data: T
  receivedAt: string
}

type Product = {
  id: number
  title: string
}

const response: ApiResponse<Product[]> = {
  data: [{ id: 1, title: 'Кофе' }],
  receivedAt: '2026-12-10T08:00:00Z'
}
```

Generic-типы удобны для контейнеров данных, страниц пагинации, результатов запросов и компонентов, работающих с разными моделями.

## Практика

1. Напишите функцию расчёта стоимости с явными типами.
2. Опишите тип callback-обработчика.
3. Создайте generic-функцию firstItem.
4. Ограничьте generic свойством id.
5. Напишите getProperty с keyof.
6. Создайте ApiResponse и примените к массиву Product.

## Частые ошибки

* Применять any вместо generics.
* Писать generic, который никак не связан с аргументом и результатом.
* Указывать слишком широкие ограничения.
* Добавлять перегрузки, которые можно выразить union.
* Забывать, что необязательный аргумент может быть undefined.

## Контрольные вопросы

1. Как TypeScript выводит generic-параметр?
2. Что делает extends в generic?
3. Для чего нужен keyof?
4. Что означает T\[K]?
5. Когда оправданы перегрузки?

## Чек-лист

* [ ] Типизирую параметры и результаты.
* [ ] Умею описывать callbacks.
* [ ] Использую generics для сохранения связи типов.
* [ ] Ограничиваю generics через extends.
* [ ] Применяю keyof и indexed access types.
