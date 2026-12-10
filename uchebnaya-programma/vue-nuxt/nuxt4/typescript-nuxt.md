---
description: >-
  Generated types, shared модели, типизация server API, inference,
  runtime-валидация и typecheck.
---

# TypeScript и типизированные границы приложения

## Цель урока

Использовать TypeScript в Nuxt 4, разделять типы по контекстам и не путать статическую проверку с проверкой реальных данных.

## 1. Generated types

Nuxt генерирует типы и TypeScript-конфигурации в **.nuxt**. Они обеспечивают типизацию auto-imports, маршрутов и частей серверного API.

После создания проекта или изменения конфигурации можно выполнить:

```bash
npx nuxt prepare
```

Не редактируйте generated files вручную.

## 2. Общие модели в shared

```ts
// shared/types/product.ts
export interface Product {
  id: string
  title: string
  price: number
  description?: string
}
```

Импорт:

```ts
import type { Product } from '~~/shared/types/product'
```

Используйте **shared** только для кода, который безопасно работает и в app, и на server.

## 3. Вывод типов из server routes

Nuxt может выводить тип ответа из обработчика собственного server API:

```ts
// server/api/products/index.get.ts
export default defineEventHandler(() => {
  return [
    { id: 'coffee', title: 'Кофе', price: 180 }
  ]
})
```

На клиенте:

```ts
const { data } = await useFetch('/api/products')
```

Где inference работает, не дублируйте один и тот же тип вручную. Для внешних API используйте явные типы и runtime-валидацию.

## 4. Типы не проверяют сеть

Generic **useFetch\<Product\[]>** сообщает TypeScript, какой тип ожидает разработчик. Он не гарантирует, что внешний сервер действительно вернул массив Product.

На границе приложения:

1. получите значение как **unknown**;
2. проверьте структуру runtime-схемой;
3. преобразуйте данные в доменную модель;
4. только после этого передавайте их в UI.

## 5. Контексты TypeScript

Nuxt 4 разделяет конфигурацию типов для разных областей: app, server, shared и node. Это помогает не смешивать DOM API с серверным кодом и корректно типизировать окружения.

Не добавляйте browser типы в server-only код и не импортируйте server-only зависимости в app.

## 6. Проверка типов

Установите инструменты, если они отсутствуют:

```bash
npm install --save-dev typescript vue-tsc
```

Подготовьте generated types:

```bash
npx nuxt prepare
```

Запустите проверку:

```bash
npx nuxt typecheck
```

Проверка может быть включена через **typescript.typeCheck** в **nuxt.config.ts**. Сверяйте требования к инструментам с версией Nuxt, используемой проектом.

## Практика

1. Создайте модель Product в shared.
2. Создайте server endpoint, возвращающий список продуктов.
3. Получите данные через useFetch.
4. Добавьте runtime-схему для внешнего источника.
5. Запустите nuxt typecheck.
6. Устраните ошибки, не используя any и не отключая strict без причины.

## Частые ошибки

* Редактировать .nuxt вручную.
* Импортировать server-only код в app.
* Считать generic runtime-валидацией.
* Дублировать типы там, где есть корректный inference.
* Использовать any вместо unknown на внешней границе.

## Контрольные вопросы

1. Для чего нужен nuxt prepare?
2. Какие типы генерирует Nuxt?
3. Что хранить в shared?
4. Почему generic useFetch не проверяет реальный JSON?
5. Для чего нужен vue-tsc?

## Чек-лист

* [ ] Использую generated types.
* [ ] Размещаю общие модели в shared.
* [ ] Разделяю app/server типы.
* [ ] Проверяю реальные данные runtime-схемой.
* [ ] Запускаю nuxt typecheck.
