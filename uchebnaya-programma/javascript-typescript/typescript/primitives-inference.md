---
description: Изучаем вывод типов, примитивы, null, unknown, any, never и литеральные типы.
---

# Примитивы, inference и базовые типы

## 1. Вывод типов — inference

TypeScript умеет определять тип по начальному значению. Это называется type inference.

```ts
let username = 'Yury'
let points = 120
const isActive = true
```

В этом примере username имеет тип string, points — number, isActive — литеральный тип true. Для обычных переменных чаще не нужно вручную повторять очевидный тип.

Аннотация полезна, когда тип не выводится из значения, когда требуется более широкий тип или когда она делает публичный контракт понятнее.

```ts
let status: 'idle' | 'loading' | 'success' = 'idle'
status = 'loading'
```

## 2. Примитивные типы

Основные типы JavaScript:

```ts
const title: string = 'Каталог'
const count: number = 12
const isVisible: boolean = true
const nothing: null = null
const missing: undefined = undefined
const uniqueId: symbol = Symbol('id')
const largeValue: bigint = 9007199254740991n
```

Для чисел TypeScript использует number: целые и дробные значения не имеют отдельных типов int и float.

Не путайте примитивы string, number, boolean с объектными обёртками String, Number и Boolean. В обычном прикладном коде используйте примитивные типы.

## 3. Массивы и функции как значения

```ts
const tags: string[] = ['vue', 'nuxt', 'typescript']
const scores: Array<number> = [10, 20, 30]

const formatter: (value: number) => string = (value) => {
  return value.toFixed(2)
}
```

Формы string\[] и Array обычно эквивалентны. Первую чаще используют для простых массивов, вторую удобно читать с вложенными типами.

## 4. any, unknown и never

any отключает проверку операций над значением. Это не безопасный универсальный тип.

```ts
let unsafe: any = 'hello'
unsafe.nonExisting.deep.call()
```

unknown также может содержать любое значение, но запрещает использовать его как конкретный тип до проверки.

```ts
function printValue(value: unknown): void {
  if (typeof value === 'string') {
    console.log(value.toUpperCase())
  } else {
    console.log('Получено значение другого типа')
  }
}
```

never обозначает значение, которое не может возникнуть. Он полезен для функций, которые всегда выбрасывают исключение, бесконечных циклов и проверки исчерпывающих вариантов.

```ts
function fail(message: string): never {
  throw new Error(message)
}
```

Правило: unknown — безопасная точка входа для неизвестных данных; any — осознанное отключение проверки; never — невозможное состояние.

## 5. null и undefined

При включённом strictNullChecks значения null и undefined не назначаются обычным типам автоматически.

```ts
let nickname: string | null = null

nickname = 'dev'
nickname = null
```

Проверяйте отсутствие значения до обращения к его свойствам:

```ts
function getLength(value: string | undefined): number {
  if (value === undefined) {
    return 0
  }

  return value.length
}
```

Оператор optional chaining ?. и nullish coalescing ?? полезны для безопасного доступа и значения по умолчанию:

```ts
const displayName = user.profile?.name ?? 'Гость'
```

Не используйте || вместо ?? механически: || заменяет любое falsy-значение, в том числе 0, false и пустую строку.

## 6. Литеральные типы и as const

Литеральный тип ограничивает значение конкретным литералом.

```ts
type Theme = 'light' | 'dark'
type HttpMethod = 'GET' | 'POST' | 'PATCH' | 'DELETE'
```

as const сохраняет литеральные значения и делает свойства readonly:

```ts
const routes = {
  home: '/',
  catalog: '/catalog',
  profile: '/profile'
} as const

type RouteName = keyof typeof routes
```

## 7. satisfies

Оператор satisfies проверяет соответствие выражения заданному типу, не заменяя при этом выведенный тип выражения типом-ограничением.

```ts
type RouteConfig = Record<string, { path: string; auth: boolean }>

const routeConfig = {
  home: { path: '/', auth: false },
  account: { path: '/account', auth: true }
} satisfies RouteConfig
```

Используйте satisfies для конфигурационных объектов, словарей и таблиц значений. Это часто точнее, чем принудительное приведение через as.

## Практика

1. Создайте тип Theme из двух допустимых значений.
2. Напишите функцию, принимающую string | null.
3. Примите unknown и безопасно обработайте строку, число и boolean.
4. Создайте объект конфигурации с as const.
5. Проверьте конфигурацию через satisfies.

## Частые ошибки

* Указывать типы у каждой переменной, хотя inference уже даёт точный результат.
* Использовать any для подавления сообщений компилятора.
* Обращаться к unknown без проверки.
* Забывать про null и undefined.
* Использовать as вместо преобразования или narrowing.

## Контрольные вопросы

1. Что такое type inference?
2. Чем unknown отличается от any?
3. Когда используется never?
4. Что меняет strictNullChecks?
5. Для чего нужны as const и satisfies?

## Чек-лист

* [ ] Различаю аннотацию и inference.
* [ ] Умею работать с null и undefined.
* [ ] Не использую any без причины.
* [ ] Проверяю unknown до использования.
* [ ] Понимаю литеральные типы и satisfies.
