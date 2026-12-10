---
description: >-
  Итоговый проект: модели каталога, фильтры, API-контракт, состояния загрузки и
  интеграция с Vue/Nuxt.
---

# Практика: типобезопасный каталог

## Цель проекта

Создайте небольшой каталог товаров с TypeScript. Задача — не просто объявить интерфейсы, а провести типы через весь поток данных: модель, фильтры, серверный ответ, запрос, состояние UI и карточку товара.

Вариант реализации: Vue 3 + Nuxt 4. Можно сначала собрать модели и composables в изолированных TypeScript-файлах, а затем интегрировать их в приложение.

## 1. Структура проекта

```
project/
├── app/
│   ├── components/
│   │   └── ProductCard.vue
│   ├── composables/
│   │   └── useProductCatalog.ts
│   └── pages/
│       └── catalog.vue
├── shared/
│   ├── types/
│   │   └── product.ts
│   └── utils/
│       └── product-filters.ts
└── server/
    └── api/
        └── products/
            └── index.get.ts
```

## 2. Модель данных

```ts
// shared/types/product.ts
export interface Product {
  id: number
  title: string
  description: string
  price: number
  category: 'coffee' | 'tea' | 'dessert'
  available: boolean
}

export type ProductCardData = Pick<
  Product,
  'id' | 'title' | 'price' | 'category' | 'available'
>

export interface ProductFilters {
  search?: string
  category?: Product['category']
  minPrice?: number
  maxPrice?: number
}
```

Тип Product описывает полную модель, ProductCardData — только данные карточки, ProductFilters — параметры фильтра. Разные слои могут иметь разные контракты.

## 3. Фильтрация без мутации исходного массива

```ts
// shared/utils/product-filters.ts
import type { Product, ProductFilters } from '../types/product'

export function filterProducts(
  products: readonly Product[],
  filters: ProductFilters
): Product[] {
  const search = filters.search?.trim().toLowerCase()

  return products.filter((product) => {
    const matchesSearch =
      !search || product.title.toLowerCase().includes(search)

    const matchesCategory =
      !filters.category || product.category === filters.category

    const matchesMin =
      filters.minPrice === undefined || product.price >= filters.minPrice

    const matchesMax =
      filters.maxPrice === undefined || product.price <= filters.maxPrice

    return matchesSearch && matchesCategory && matchesMin && matchesMax
  })
}
```

Функция принимает readonly-массив, поскольку не должна изменять исходные данные. Каждое условие вынесено в отдельную переменную, чтобы фильтр было легко тестировать и читать.

## 4. Серверный endpoint

```ts
// server/api/products/index.get.ts
import type { Product } from '~~/shared/types/product'

const products: Product[] = [
  {
    id: 1,
    title: 'Эспрессо',
    description: 'Крепкий кофе',
    price: 180,
    category: 'coffee',
    available: true
  },
  {
    id: 2,
    title: 'Зелёный чай',
    description: 'Лёгкий чай',
    price: 150,
    category: 'tea',
    available: true
  }
]

export default defineEventHandler(() => products)
```

В учебном примере данные хранятся в памяти. В реальном приложении сервер получает их из базы данных и обязан обрабатывать ошибки, авторизацию и валидацию параметров. Не переносите клиентские фильтры в серверный слой без проверки входных значений.

## 5. Типизированный composable

```ts
// app/composables/useProductCatalog.ts
import type { Product, ProductFilters } from '~~/shared/types/product'
import { filterProducts } from '~~/shared/utils/product-filters'

export function useProductCatalog() {
  const filters = reactive<ProductFilters>({})
  const { data, status, error, refresh } =
    useFetch<Product[]>('/api/products')

  const visibleProducts = computed(() =>
    filterProducts(data.value ?? [], filters)
  )

  return {
    filters,
    products: data,
    visibleProducts,
    status,
    error,
    refresh
  }
}
```

Здесь показана локальная фильтрация после получения списка. Для большого каталога фильтры следует отправлять на сервер через query-параметры и учитывать пагинацию. Для этого нужно типизировать параметры запроса и проверять их в server handler.

## 6. Компонент карточки

```vue
<script setup lang="ts">
import type { ProductCardData } from '~~/shared/types/product'

defineProps<{
  product: ProductCardData
}>()

const emit = defineEmits<{
  select: [id: number]
}>()
</script>

<template>
  <article>
    <h2>{{ product.title }}</h2>
    <p>{{ product.price }} ₽</p>
    <p>{{ product.available ? 'В наличии' : 'Нет в наличии' }}</p>
    <button
      type="button"
      :disabled="!product.available"
      @click="emit('select', product.id)"
    >
      Выбрать
    </button>
  </article>
</template>
```

## 7. Состояния интерфейса

Не храните несколько независимых boolean, если они могут образовать невозможные комбинации. Для сложной асинхронной логики используйте union-состояние:

```ts
type CatalogState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T[] }
  | { status: 'error'; message: string }
```

При использовании Nuxt useFetch уже предоставляет status, data и error. Не дублируйте его состояние без необходимости. Этот union полезен для самостоятельных сервисов и компонентов, которые управляют запросом вручную.

## 8. Обязательные требования

* strict включён;
* нет необоснованного any;
* модели отделены от UI-компонентов;
* фильтрация не мутирует исходные данные;
* props и emits типизированы;
* неизвестные входящие данные проверяются в runtime;
* обработаны pending, error и пустой список;
* корректно обрабатываются null и undefined;
* серверный код не попадает в клиентский bundle.

## 9. Дополнительные задания

1. Добавьте сортировку по цене и названию.
2. Реализуйте страницу товара по id.
3. Добавьте пагинацию с generic-типом Page.
4. Создайте runtime-схему проверки продукта.
5. Добавьте форму редактирования на основе Omit и Partial.
6. Покройте filterProducts тестами для пустого списка, отсутствующих фильтров и граничных цен.

## 10. Итоговая проверка

```bash
npx nuxt typecheck
```

Запустите проект, проверьте интерфейс в браузере и отдельно проверьте ошибочные входные данные. Успешная проверка типов не заменяет ручное тестирование и runtime-валидацию.

## Критерии оценки

| Критерий    | Что проверяется                        |
| ----------- | -------------------------------------- |
| Модели      | Типы отражают реальные данные          |
| Функции     | Аргументы и результаты типизированы    |
| Narrowing   | Нет небезопасного доступа к union      |
| Generics    | Повторяемые контракты переиспользуются |
| Vue/Nuxt    | Props, emits и запросы типизированы    |
| Надёжность  | Внешние данные проверяются в runtime   |
| Архитектура | UI, shared и server разделены          |

## Результат

После завершения проекта вы должны уметь самостоятельно проектировать типы для реального frontend-приложения, выявлять ошибки по диагностике TypeScript и понимать, где статической типизации недостаточно.

## Контрольные вопросы

1. Чем unknown отличается от any?
2. Для чего нужен narrowing?
3. Когда выбирать interface, а когда type?
4. Как работают generics?
5. Что такое utility types?
6. Почему TypeScript не валидирует JSON во время выполнения?
7. Как типизировать props и emits во Vue?
8. Как проверять типы Nuxt-приложения?

## Чек-лист

* [ ] Могу объяснить ключевые концепции модуля.
* [ ] Выполнил итоговый проект самостоятельно.
* [ ] Проверил код, обработку ошибок и граничные случаи.
* [ ] Могу обосновать архитектурные решения.
