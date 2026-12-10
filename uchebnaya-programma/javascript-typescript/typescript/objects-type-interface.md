---
description: >-
  Изучаем формы объектов, опциональные и readonly-поля, структурную типизацию,
  type и interface.
---

# Объекты, type и interface

## 1. Типизация формы объекта

В TypeScript тип объекта описывает его свойства и допустимые значения:

```ts
type User = {
  id: number
  name: string
  email: string
}

const user: User = {
  id: 1,
  name: 'Анна',
  email: 'anna@example.com'
}
```

Если обязательное свойство отсутствует или имеет неверный тип, компилятор сообщит об ошибке.

## 2. Необязательные свойства и readonly

```ts
type Profile = {
  readonly id: number
  name: string
  bio?: string
}
```

Знак ? означает, что свойства может не быть. При чтении его значение будет иметь тип string | undefined.

readonly запрещает переприсваивать свойство через эту типовую ссылку. Он не выполняет глубокую заморозку объекта и не гарантирует неизменность извне.

## 3. type и interface

Оба механизма позволяют описывать объектные контракты.

```ts
type Product = {
  id: string
  title: string
}

interface Category {
  id: string
  title: string
}
```

interface удобно применять для публичных объектных контрактов, которые предполагается расширять через extends или декларативное слияние. type универсальнее: он описывает union, intersection, примитивные псевдонимы, кортежи и условные типы.

```ts
interface BaseEntity {
  id: string
}

interface Product extends BaseEntity {
  title: string
  price: number
}

type ApiResult = Product | { message: string }
```

Не существует правила «всегда только interface» или «всегда только type». Выбирайте единый стиль проекта, учитывая возможность union и расширения.

## 4. Структурная типизация

TypeScript в основном сравнивает совместимость по форме, а не по имени типа.

```ts
type Point = { x: number; y: number }

function move(point: Point): void {
  console.log(point.x, point.y)
}

const position = { x: 10, y: 20, label: 'start' }
move(position)
```

Дополнительное свойство не мешает передаче уже созданной переменной, если нужные поля присутствуют. Но при непосредственном создании объектного литерала TypeScript применяет excess property checks:

```ts
move({ x: 10, y: 20, label: 'start' }) // ошибка для лишнего свойства
```

Такая проверка помогает находить опечатки в объектных литералах, но не превращает систему типов в полностью номинальную.

## 5. Вложенные объекты и композиция

```ts
type Address = {
  city: string
  street: string
}

type Customer = {
  id: string
  name: string
  address: Address
}
```

Повторно используйте маленькие типы. Это делает модель понятнее и уменьшает дублирование.

## 6. Индексная сигнатура и Record

Когда набор ключей заранее неизвестен, можно описать индексную сигнатуру:

```ts
type Translations = {
  [key: string]: string
}
```

Для словаря с заданным типом значений часто удобнее Record:

```ts
type UserRole = 'admin' | 'editor' | 'viewer'
type Permissions = Record<UserRole, string[]>

const permissions: Permissions = {
  admin: ['read', 'write', 'delete'],
  editor: ['read', 'write'],
  viewer: ['read']
}
```

Record заставляет перечислить каждый ключ из union. Это полезно для конфигураций, локализаций и таблиц соответствия.

## 7. Сужение через оператор in

```ts
type Card = { title: string; image: string }
type Notice = { message: string }

function render(item: Card | Notice): string {
  if ('title' in item) {
    return item.title
  }

  return item.message
}
```

Проверка in помогает определить, какая ветка union сейчас доступна. Для сложных моделей лучше использовать явное discriminant-свойство, которое разбирается в следующем уроке.

## Практика

1. Опишите Product с обязательными id, title, price и необязательным description.
2. Создайте Category, расширяющий базовую сущность.
3. Опишите словарь настроек через Record.
4. Передайте переменную с дополнительным полем в функцию и сравните с непосредственным объектным литералом.
5. Разделите большую модель Customer на адрес и основные данные.

## Частые ошибки

* Считать interface и type полностью разными системами типов.
* Делать все свойства optional ради удобства.
* Использовать индексную сигнатуру, когда известен конечный список ключей.
* Ожидать, что readonly заморозит объект в runtime.
* Пытаться включить «точную объектную типизацию» одним объявлением type.

## Контрольные вопросы

1. Когда использовать interface, а когда type?
2. Что означает структурная типизация?
3. Как работает optional property?
4. Для чего нужен Record?
5. Почему лишнее свойство может вызывать ошибку в одном случае и не вызывать в другом?

## Чек-лист

* [ ] Описываю формы объектов.
* [ ] Использую optional и readonly осознанно.
* [ ] Умею расширять интерфейсы.
* [ ] Понимаю структурную типизацию.
* [ ] Применяю Record для словарей и конфигураций.
