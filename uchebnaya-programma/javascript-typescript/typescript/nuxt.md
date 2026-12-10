---
description: >-
  Настраиваем типизированный Nuxt 4-проект, используем generated types, shared,
  server API, useFetch и useAsyncData.
---

# TypeScript с Nuxt 4

## 1. TypeScript в Nuxt

Nuxt 4 построен с полноценной поддержкой TypeScript. Типы генерируются на основе конфигурации проекта, маршрутов, модулей и auto-imports. Nuxt предоставляет среду разработки, в которой многие composables и компоненты доступны без ручного импорта.

Практическое правило: используйте сгенерированные Nuxt-типы и инструменты проекта. Не редактируйте файлы в **.nuxt** вручную — они пересоздаются. Если нужны собственные модели, храните их в исходниках приложения.

## 2. Структура проекта Nuxt 4

Типовой фрагмент структуры:

```
project/
├── app/
│   ├── components/
│   ├── composables/
│   ├── pages/
│   ├── layouts/
│   ├── middleware/
│   └── app.vue
├── shared/
│   ├── types/
│   └── utils/
├── server/
│   ├── api/
│   └── utils/
├── nuxt.config.ts
├── package.json
└── tsconfig.json
```

**app** содержит клиентскую часть приложения. **shared** предназначен для кода, который безопасно используется и в приложении, и на сервере. **server** содержит серверную логику Nitro. Не импортируйте серверные модули в клиентский код.

## 3. Общие модели в shared

```ts
// shared/types/product.ts
export interface Product {
  id: number
  title: string
  price: number
  categoryId: number
  description?: string
}

export interface ProductFilters {
  categoryId?: number
  search?: string
}
```

Храните общие контракты в **shared/types**, если ими действительно пользуются несколько слоёв. Серверные секреты, доступ к базе данных и runtime-only реализации туда помещать нельзя.

## 4. Типизированный серверный маршрут

```ts
// server/api/products/index.get.ts
import type { Product } from '~~/shared/types/product'

export default defineEventHandler((): Product[] => {
  return [
    { id: 1, title: 'Кофе', price: 180, categoryId: 1 },
    { id: 2, title: 'Чай', price: 140, categoryId: 2 }
  ]
})
```

Nuxt и Nitro могут выводить тип результата из обработчика маршрута. Это помогает связать серверный endpoint с клиентским запросом. Фактический запрос всё равно остаётся сетевой границей, особенно если данные приходят из внешней системы или базы с динамической схемой.

## 5. useFetch

```vue
<script setup lang="ts">
import type { Product } from '~~/shared/types/product'

const { data, status, error, refresh } = await useFetch<Product[]>('/api/products')
</script>

<template>
  <section>
    <p v-if="status === 'pending'">Загрузка...</p>
    <p v-else-if="error">Не удалось загрузить каталог</p>
    <ul v-else>
      <li v-for="product in data ?? []" :key="product.id">
        {{ product.title }} — {{ product.price }}
      </li>
    </ul>
  </section>
</template>
```

Generic **useFetch\<Product\[]>** задаёт ожидаемый тип для TypeScript. Сам generic не проверяет JSON во время выполнения. Если endpoint полностью находится под вашим контролем и типы выводятся из серверного маршрута, предпочитайте использовать inference там, где он работает корректно, вместо повторения одного типа в нескольких местах.

## 6. useAsyncData

**useAsyncData** подходит для асинхронной логики, которая возвращает данные и должна интегрироваться с SSR и payload Nuxt:

```ts
const { data, status, error } = await useAsyncData(
  'featured-products',
  () => $fetch('/api/products/featured')
)
```

Для внешнего API можно явно задать ожидаемый тип результата, но не забывайте о runtime-валидации. Ключ **useAsyncData** должен быть стабильным и отражать ресурс или параметры запроса, чтобы кеширование и дедупликация работали предсказуемо.

## 7. Типизация composables Nuxt

```ts
// app/composables/useProducts.ts
import type { Product } from '~~/shared/types/product'

export function useProducts() {
  return useFetch<Product[]>('/api/products')
}
```

Composables в **app/composables** автоматически доступны в Nuxt при стандартной конфигурации auto-import. Автоматический импорт не отменяет необходимость импортировать типы, если они используются как обычные TypeScript-типы из файла. Для типов используйте **import type**.

## 8. Runtime Config и типы

Для публичной и секретной конфигурации используйте **nuxt.config.ts** и **useRuntimeConfig**. Не помещайте секреты в **public**. Типы конфигурации помогают в разработке, но секретность обеспечивается местом хранения и серверным использованием, а не аннотацией TypeScript.

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    apiSecret: '',
    public: {
      apiBase: '/api'
    }
  }
})
```

На сервере читайте секрет из runtime config в серверном коде. В клиентской части доступна публичная часть конфигурации. Не импортируйте server utilities в app.

## 9. Проверка типов в Nuxt

Nuxt генерирует TypeScript-конфигурации и типы в каталоге **.nuxt**. После создания проекта или изменения конфигурации их можно подготовить командой:

```bash
npx nuxt prepare
```

Для отдельной проверки типов используйте:

```bash
npx nuxt typecheck
```

Команда запускает **vue-tsc**. В зависимости от версии и настроек проекта для неё могут потребоваться dev-зависимости **typescript** и **vue-tsc**:

```bash
npm install --save-dev typescript vue-tsc
```

По умолчанию Nuxt не обязательно выполняет полную проверку типов при каждом запуске dev-сервера или сборке. Её можно включить в **nuxt.config.ts**:

```ts
export default defineNuxtConfig({
  typescript: {
    typeCheck: true
  }
})
```

Включение этой опции также требует установленных инструментов проверки типов. Не добавляйте собственные ручные декларации для auto-imports, если Nuxt уже генерирует их.

## 10. Границы ответственности

* TypeScript проверяет исходный код.
* Nuxt генерирует типы и связывает части приложения.
* Nitro обрабатывает серверные маршруты.
* **useFetch** и **useAsyncData** интегрируют загрузку данных с Nuxt.
* Runtime-схема валидирует реальные данные на границе приложения.

## Практика

1. Создайте **Product** и **ProductFilters** в **shared/types**.
2. Добавьте GET-маршрут **server/api/products**.
3. Получите данные через **useFetch** на странице.
4. Отобразите pending, error и success-состояния.
5. Вынесите повторяемый запрос в composable.
6. Запустите **nuxt typecheck** и устраните ошибки без отключения strict-проверок.

## Частые ошибки

* Редактировать **.nuxt** вручную.
* Импортировать серверный код в **app**.
* Хранить секреты в **runtimeConfig.public**.
* Считать generic **useFetch** runtime-валидатором.
* Дублировать типы в каждом слое вместо вывода там, где он доступен.
* Использовать **useFetch** и обычный **fetch** как взаимозаменяемые средства, игнорируя SSR и Nuxt payload.

## Контрольные вопросы

1. Для чего нужны **shared** и **server** в Nuxt 4?
2. Где размещать общие типы?
3. Чем **useFetch** отличается от обычного fetch в контексте Nuxt?
4. Проверяет ли generic реальный JSON?
5. Почему нельзя редактировать **.nuxt** вручную?
6. Что делает команда **nuxt prepare**?
7. Какие зависимости нужны для **nuxt typecheck**?

## Чек-лист

* [ ] Понимаю структуру Nuxt 4.
* [ ] Разделяю **app**, **shared** и **server**.
* [ ] Типизирую server API и запросы.
* [ ] Использую **useFetch** и **useAsyncData** по назначению.
* [ ] Подготавливаю generated types.
* [ ] Запускаю Nuxt typecheck.
* [ ] Не подменяю runtime-валидацию TypeScript-типами.
