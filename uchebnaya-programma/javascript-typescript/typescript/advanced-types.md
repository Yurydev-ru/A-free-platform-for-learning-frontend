---
description: >-
  Осваиваем встроенные utility types, keyof, indexed access, mapped и
  conditional types, infer и satisfies.
---

# Utility, mapped и conditional types

## 1. Встроенные utility types

TypeScript предоставляет типы-преобразователи, которые помогают получать новые модели из существующих.

```ts
type User = {
  id: number
  name: string
  email: string
  age?: number
}

type UserPreview = Pick<User, 'id' | 'name'>
type UserWithoutEmail = Omit<User, 'email'>
type UserUpdate = Partial<User>
type RequiredUser = Required<User>
type ReadonlyUser = Readonly<User>
```

Основные инструменты:

* Partial делает свойства необязательными;
* Required делает их обязательными;
* Readonly помечает свойства readonly;
* Pick\<T, K> выбирает указанные свойства;
* Omit\<T, K> исключает свойства;
* Record\<K, T> создаёт объект со значениями типа T;
* Exclude\<T, U> исключает из union типы, совместимые с U;
* Extract\<T, U> оставляет совместимые варианты;
* NonNullable исключает null и undefined;
* ReturnType извлекает тип результата функции;
* Parameters извлекает тип кортежа параметров.

## 2. keyof и indexed access types

```ts
type UserKey = keyof User
type UserName = User['name']
type UserValue = User[keyof User]
```

keyof превращает ключи объекта в union. T\[K] получает тип свойства. Эти инструменты служат основой для generic-функций и mapped types.

## 3. Mapped types

Mapped type проходит по ключам другого типа и формирует новую структуру.

```ts
type Optional<T> = {
  [K in keyof T]?: T[K]
}

type Mutable<T> = {
  -readonly [K in keyof T]: T[K]
}
```

Модификаторы ? и readonly можно добавлять или снимать. Собственная реализация Partial — классический пример mapped type.

## 4. Conditional types

Conditional type выбирает результат в зависимости от отношения типов:

```ts
type IsString<T> = T extends string ? true : false

type A = IsString<'hello'>
type B = IsString<number>
```

Если условие работает с naked type parameter, conditional type может распределяться по union:

```ts
type ToArray<T> = T extends unknown ? T[] : never
type Result = ToArray<string | number>
```

Result становится string\[] | number\[]. Если распределение не требуется, оберните обе стороны проверки в кортеж: \[T] extends \[U].

## 5. infer

infer позволяет извлекать часть типа внутри conditional type:

```ts
type UnwrapPromise<T> =
  T extends Promise<infer Value> ? Value : T

type Data = UnwrapPromise<Promise<{ id: number }>>
```

В стандартной библиотеке уже есть ReturnType и Awaited. Перед созданием собственного преобразователя проверьте, не существует ли встроенный utility type.

## 6. Практические композиции

```ts
type Product = {
  id: string
  title: string
  description: string
  price: number
  archived: boolean
}

type ProductCardData = Pick<Product, 'id' | 'title' | 'price'>
type ProductFormData = Omit<Product, 'id' | 'archived'>
type ProductPatch = Partial<ProductFormData>
```

Так можно разделить модель хранения, данные карточки и форму редактирования. Не обязательно использовать одну и ту же структуру для каждого слоя приложения.

## 7. satisfies и точная конфигурация

```ts
type NavigationItem = {
  label: string
  href: string
  protected: boolean
}

const navigation = {
  home: { label: 'Главная', href: '/', protected: false },
  account: { label: 'Аккаунт', href: '/account', protected: true }
} satisfies Record<string, NavigationItem>

type NavigationKey = keyof typeof navigation
```

satisfies проверяет контракт, сохраняя полезную конкретику вывода типа. Это особенно удобно для конфигураций и словарей.

## 8. Не усложняйте типовую систему

Сложные conditional types могут ухудшить читаемость и диагностику ошибок. Предпочитайте:

1. простые объектные типы;
2. union и generics;
3. встроенные utility types;
4. собственные mapped и conditional types только при повторяемой реальной задаче.

Типовая магия не является целью сама по себе.

## Практика

1. Создайте UserPreview через Pick.
2. Сделайте тип обновления через Partial.
3. Получите union ключей через keyof.
4. Напишите собственный ReadonlyMapped.
5. Извлеките результат Promise через Awaited или собственный conditional type.
6. Проверьте конфигурацию через satisfies.

## Частые ошибки

* Писать собственные типы вместо встроенных utility types.
* Слишком широко применять Partial к моделям, где поля должны оставаться обязательными.
* Путать keyof T и T\[keyof T].
* Не понимать distributive conditional types.
* Строить чрезмерно сложные типы ради короткого кода.

## Контрольные вопросы

1. Чем отличаются Pick и Omit?
2. Что делает Partial?
3. Как работает mapped type?
4. Для чего нужен infer?
5. В каком случае conditional type распределяется по union?

## Чек-лист

* [ ] Использую основные utility types.
* [ ] Понимаю keyof и indexed access.
* [ ] Умею читать mapped types.
* [ ] Понимаю conditional types и infer.
* [ ] Не создаю сложные типы без практической необходимости.
