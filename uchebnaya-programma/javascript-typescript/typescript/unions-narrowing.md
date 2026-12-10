---
description: >-
  Учимся моделировать варианты данных, сужать union и проверять исчерпывающие
  ветки через never.
---

# Union, intersection и narrowing

## 1. Union types

Union описывает значение, которое может принадлежать одному из нескольких типов:

```ts
type Identifier = string | number

function findById(id: Identifier): void {
  console.log(id)
}
```

Пока тип не сужен, можно выполнять только операции, безопасные для всех вариантов union.

```ts
function formatId(id: string | number): string {
  if (typeof id === 'number') {
    return id.toFixed(0)
  }

  return id.toUpperCase()
}
```

## 2. Intersection types

Intersection объединяет требования нескольких типов:

```ts
type Timestamped = {
  createdAt: Date
}

type Identified = {
  id: string
}

type RecordItem = Timestamped & Identified
```

Объект RecordItem должен содержать свойства из обоих типов. Intersection не всегда означает простое слияние: несовместимые свойства могут привести к невозможному типу.

## 3. Narrowing

Narrowing — сужение множества возможных типов на основании проверок. TypeScript анализирует контрольный поток и понимает, какие значения доступны после условия.

Основные проверки:

* typeof для примитивов;
* instanceof для экземпляров классов;
* in для наличия свойства;
* сравнение с конкретными литералами;
* пользовательские type guards;
* проверка discriminant-поля.

```ts
function print(value: string | Date): string {
  if (value instanceof Date) {
    return value.toISOString()
  }

  return value.toUpperCase()
}
```

## 4. Discriminated unions

Для моделей состояний используйте общее поле-дискриминатор с литеральными значениями.

```ts
type RequestState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string }

function getMessage(state: RequestState): string {
  switch (state.status) {
    case 'idle':
      return 'Ожидание'
    case 'loading':
      return 'Загрузка'
    case 'success':
      return 'Получено: ' + state.data.length
    case 'error':
      return state.message
  }
}
```

В каждой ветке TypeScript автоматически знает доступные поля. Эта модель лучше, чем объект с множеством независимых булевых флагов, которые допускают противоречивые состояния вроде isLoading и isError одновременно.

## 5. Пользовательские type guards

Функция может сообщить компилятору, что значение удовлетворяет типу:

```ts
type User = { id: number; name: string }

function isUser(value: unknown): value is User {
  if (typeof value !== 'object' || value === null) {
    return false
  }

  return (
    'id' in value &&
    typeof value.id === 'number' &&
    'name' in value &&
    typeof value.name === 'string'
  )
}
```

Type predicate value is User влияет на статическую проверку. Поэтому реализация guard обязана действительно проверять все критичные поля. Неправильный guard может обмануть компилятор и сделать код небезопасным.

## 6. never и исчерпывающая проверка

Когда switch обработал все варианты union, остаток должен стать never:

```ts
function assertNever(value: never): never {
  throw new Error('Необработанный вариант: ' + String(value))
}

function label(state: RequestState): string {
  switch (state.status) {
    case 'idle':
      return 'Ожидание'
    case 'loading':
      return 'Загрузка'
    case 'success':
      return 'Успех'
    case 'error':
      return 'Ошибка'
    default:
      return assertNever(state)
  }
}
```

Если в RequestState добавится новый вариант, компилятор укажет на неучтённую ветку. Это особенно ценно в системах состояний и бизнес-логике.

## 7. Не путайте narrowing и проверку данных

Проверка типа помогает компилятору понимать значение, но реальную проверку внешних данных нужно реализовать. Объект из localStorage, формы или API должен считаться недоверенным, пока приложение не подтвердит его структуру.

## Практика

1. Создайте union для идентификатора.
2. Описывайте загрузку данных через discriminated union.
3. Реализуйте type guard для User.
4. Добавьте новый статус и проверьте, как exhaustiveness check находит пропущенную ветку.
5. Разделите один большой объект состояния на корректные варианты.

## Частые ошибки

* Читать свойства union до narrowing.
* Заменять discriminated union множеством boolean-полей.
* Писать type guard, который проверяет только одно свойство.
* Использовать as для обхода недостающего варианта.
* Забывать обработать новый вариант union после расширения модели.

## Контрольные вопросы

1. Чем union отличается от intersection?
2. Что такое narrowing?
3. Для чего нужно discriminant-поле?
4. Как работает type predicate?
5. Почему never полезен в switch?

## Чек-лист

* [ ] Умею сужать union.
* [ ] Моделирую состояния через discriminated union.
* [ ] Создаю корректные type guards.
* [ ] Проверяю все варианты через never.
* [ ] Не путаю статическую типизацию с runtime-валидацией.
