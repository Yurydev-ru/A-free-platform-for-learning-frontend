---
description: >-
  Типизируем элементы DOM, обработчики событий, JSON и сетевые запросы, не
  доверяя внешним данным.
---

# DOM, события и Fetch API

## 1. Типизация DOM-элементов

querySelector возвращает элемент или null. Тип может быть слишком общим, если не указан generic:

```ts
const input = document.querySelector<HTMLInputElement>('#email')

if (input) {
  input.value = 'user@example.com'
}
```

Generic здесь описывает ожидаемый тип найденного элемента для TypeScript, но не проверяет DOM во время выполнения. Если селектор указывает не на input, приведение типа может оказаться неверным.

При динамической разметке проверяйте элемент:

```ts
const element = document.querySelector('#submit')

if (element instanceof HTMLButtonElement) {
  element.disabled = true
}
```

## 2. События

```ts
const button = document.querySelector<HTMLButtonElement>('#save')

button?.addEventListener('click', (event: MouseEvent) => {
  console.log(event.clientX, event.clientY)
})
```

Тип события зависит от способа подписки. Для input и change обычно используются Event или InputEvent в зависимости от конкретного сценария. Event.target имеет общий тип EventTarget | null, поэтому при обращении к value может понадобиться проверка:

```ts
function handleInput(event: Event): void {
  const target = event.target

  if (target instanceof HTMLInputElement) {
    console.log(target.value)
  }
}
```

Не используйте event.target as HTMLInputElement без понимания того, на какой элемент фактически навешан обработчик.

## 3. Fetch и тип ответа

Fetch возвращает Promise. Метод json() возвращает данные, которые нельзя автоматически считать проверенными только потому, что вы написали generic в своём коде.

```ts
async function loadUsers(): Promise<unknown> {
  const response = await fetch('/api/users')

  if (!response.ok) {
    throw new Error('Ошибка HTTP: ' + response.status)
  }

  return response.json()
}
```

Response.ok нужно проверять явно. Fetch не выбрасывает исключение только из-за статусов 404 или 500.

## 4. Runtime-проверка JSON

Данные из сети — внешняя граница приложения. Проверяйте их перед использованием:

```ts
type User = {
  id: number
  name: string
}

function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    typeof value.id === 'number' &&
    'name' in value &&
    typeof value.name === 'string'
  )
}

async function loadUser(): Promise<User> {
  const response = await fetch('/api/user')

  if (!response.ok) {
    throw new Error('Не удалось загрузить пользователя')
  }

  const payload: unknown = await response.json()

  if (!isUser(payload)) {
    throw new Error('Некорректный формат ответа')
  }

  return payload
}
```

Для крупных схем обычно используют runtime-библиотеку валидации, например Zod или Valibot. TypeScript-типы и runtime-схемы решают связанные, но разные задачи: первые проверяют исходный код, вторые — реальные значения.

## 5. Обработка ошибок

catch может получить неизвестное значение. В strict-проекте рассматривайте его как unknown:

```ts
try {
  await loadUser()
} catch (error: unknown) {
  if (error instanceof Error) {
    console.error(error.message)
  } else {
    console.error('Неизвестная ошибка')
  }
}
```

Не объявляйте error: Error во всех случаях без проверки: выбросить можно любое значение.

## 6. AbortController

```ts
async function searchUsers(query: string): Promise<unknown> {
  const controller = new AbortController()

  const timeoutId = setTimeout(() => controller.abort(), 5000)

  try {
    const response = await fetch(
      '/api/users?search=' + encodeURIComponent(query),
      { signal: controller.signal }
    )

    if (!response.ok) {
      throw new Error('HTTP ' + response.status)
    }

    return await response.json()
  } finally {
    clearTimeout(timeoutId)
  }
}
```

В интерфейсе контроллер обычно хранится на время запроса и отменяется при новом поиске или размонтировании компонента. Отмена запроса не заменяет обработку остальных ошибок.

## 7. Практические правила

* Типизируйте DOM-элементы по реальному HTML-элементу.
* Помните, что querySelector может вернуть null.
* Проверяйте Response.ok.
* Считайте JSON неизвестным до проверки.
* Обрабатывайте catch как unknown.
* Не путайте типовую аннотацию с проверкой реальных данных.

## Практика

1. Найдите input через querySelector.
2. Обработайте click и input.
3. Напишите функцию fetch, возвращающую Promise.
4. Проверьте HTTP-статус и форму данных через type guard.
5. Добавьте отмену долгого запроса через AbortController.

## Частые ошибки

* Считать, что fetch выбрасывает ошибку при 404.
* Полагать, что response.json() валидирует JSON.
* Игнорировать null из querySelector.
* Использовать event.target.value без проверки типа.
* Считать любое значение в catch объектом Error.

## Контрольные вопросы

1. Почему querySelector возвращает nullable-значение?
2. Чем EventTarget отличается от HTMLInputElement?
3. Что проверяет Response.ok?
4. Почему JSON сначала должен быть unknown?
5. Для чего нужен AbortController?

## Чек-лист

* [ ] Проверяю DOM-элементы.
* [ ] Указываю корректные типы событий.
* [ ] Проверяю HTTP-ответы.
* [ ] Валидирую внешние данные во время выполнения.
* [ ] Безопасно обрабатываю ошибки и отмену запросов.
