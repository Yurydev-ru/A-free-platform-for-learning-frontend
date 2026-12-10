---
description: >-
  Типизируем коллекции, tuples, readonly-массивы, enum и альтернативы на
  объектных литералах.
---

# Массивы, кортежи и перечисления

## 1. Типизация массивов

Массив содержит элементы одного заявленного типа:

```ts
const names: string[] = ['Анна', 'Иван']
const prices: Array<number> = [120, 240, 360]
```

Если TypeScript видит начальное значение, он обычно выводит тип сам:

```ts
const ids = [1, 2, 3]
ids.push(4)
```

Если массив должен принимать несколько видов значений, явно задайте union:

```ts
const values: (string | number)[] = ['one', 2, 'three']
```

Скобки важны: (string | number)\[] — массив строк и чисел; string | number\[] — строка или массив чисел.

## 2. Readonly-массивы

Если функция должна только читать элементы, используйте readonly-массив:

```ts
function sum(values: readonly number[]): number {
  return values.reduce((total, value) => total + value, 0)
}
```

Внутри функции нельзя вызывать push, splice и другие мутирующие методы. Это полезно для API, которые не должны изменять входные данные.

Readonly не делает глубокую заморозку объекта в runtime. Это ограничение TypeScript на уровне типов.

## 3. Кортежи — tuples

Кортеж задаёт фиксированную структуру по позициям:

```ts
type Coordinates = [latitude: number, longitude: number]

const location: Coordinates = [52.37, 4.89]
```

Обычный массив допускает произвольное число элементов одного типа. Кортеж фиксирует позиции и тип каждого элемента.

Кортеж может содержать необязательные элементы и остаток:

```ts
type UserRecord = [id: number, name: string, active?: boolean]
type TextRow = [string, ...string[]]
```

Не превращайте каждый массив в tuple. Используйте кортежи там, где позиция имеет смысл: координаты, пара ключ/значение, результат с фиксированными слотами.

## 4. Enum

Enum создаёт именованный набор констант:

```ts
enum OrderStatus {
  Pending = 'pending',
  Paid = 'paid',
  Shipped = 'shipped'
}

const status: OrderStatus = OrderStatus.Pending
```

В отличие от большинства типов TypeScript, enum создаёт JavaScript-представление в runtime. Это может быть полезно при интеграции с API или кодом, который ожидает enum-объект, но добавляет отдельную runtime-конструкцию.

## 5. Альтернатива enum: объект as const

Для фронтенд-приложений часто достаточно объекта:

```ts
export const ORDER_STATUS = {
  PENDING: 'pending',
  PAID: 'paid',
  SHIPPED: 'shipped'
} as const

export type OrderStatus =
  (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS]
```

Получается обычный JavaScript-объект и union из его значений. Такой вариант прозрачен при сериализации JSON и удобно работает с API.

## 6. const enum

const enum рассчитан на встраивание значений при компиляции. Но его поведение зависит от компилятора и сборочной цепочки. При публикации библиотек, использовании isolatedModules и транспиляции сторонними инструментами он может создавать проблемы совместимости.

Не выбирайте const enum только ради экономии нескольких байт. Для большинства UI-приложений проще использовать union или объект as const.

## 7. Типизация операций с массивами

```ts
type Product = {
  id: number
  title: string
  price: number
}

const products: Product[] = [
  { id: 1, title: 'Кофе', price: 180 },
  { id: 2, title: 'Чай', price: 140 }
]

const expensive = products.filter((product) => product.price > 150)
const titles = products.map((product) => product.title)
const found = products.find((product) => product.id === 2)
```

find возвращает Product | undefined, потому что элемент может не существовать. filter возвращает массив элементов, удовлетворяющих условию. Не убирайте undefined у find через as без проверки.

## Практика

1. Создайте массив Product.
2. Реализуйте фильтрацию по цене и поиск по id.
3. Создайте readonly-массив и убедитесь, что push вызывает ошибку.
4. Опишите координаты через tuple.
5. Сделайте объект статусов через as const и получите union автоматически.

## Частые ошибки

* Не группировать union в типе массива скобками.
* Считать readonly runtime-защитой.
* Использовать tuple для обычного списка.
* Не учитывать undefined у find.
* Выбирать enum без учёта сборки и сериализации.

## Контрольные вопросы

1. Чем tuple отличается от массива?
2. Когда полезен readonly?
3. Создаёт ли enum runtime-объект?
4. Как получить union из as const?
5. Почему find может вернуть undefined?

## Чек-лист

* [ ] Типизирую массивы и массивы union.
* [ ] Умею описывать tuple.
* [ ] Понимаю readonly.
* [ ] Различаю enum и объект as const.
* [ ] Корректно обрабатываю результат find.
