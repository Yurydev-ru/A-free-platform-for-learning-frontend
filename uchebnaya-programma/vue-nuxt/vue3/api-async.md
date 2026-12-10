# API, асинхронные данные и состояния загрузки

## Цель урока

Организовать загрузку данных в Vue-компоненте, обработать все состояния запроса, проверить внешний JSON и отменить ненужную операцию.

## 1. Загрузка данных

В браузерном Vue-приложении для HTTP-запросов можно использовать Fetch API. Запрос обычно запускается при монтировании компонента, по действию пользователя или при изменении параметра.

Не считайте данные из сети корректными только потому, что TypeScript описывает ожидаемую структуру. JSON необходимо проверить во время выполнения.

```ts
interface Product {
  id: string
  title: string
  price: number
}

function isProduct(value: unknown): value is Product {
  if (typeof value !== 'object' || value === null) {
    return false
  }

  return (
    'id' in value &&
    typeof value.id === 'string' &&
    'title' in value &&
    typeof value.title === 'string' &&
    'price' in value &&
    typeof value.price === 'number'
  )
}

function isProductArray(value: unknown): value is Product[] {
  return Array.isArray(value) && value.every(isProduct)
}
```

Для сложных API-контрактов обычно удобнее использовать runtime-библиотеку схем, например Zod или Valibot.

## 2. Состояния интерфейса

Запрос — не только данные. Интерфейс должен различать:

* **idle** — запрос ещё не запускался;
* **loading** — загрузка выполняется;
* **success** — данные получены;
* **error** — произошла ошибка;
* **empty** — успешный ответ не содержит элементов.

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

interface Product {
  id: string
  title: string
  price: number
}

function isProduct(value: unknown): value is Product {
  if (typeof value !== 'object' || value === null) return false

  return (
    'id' in value &&
    typeof value.id === 'string' &&
    'title' in value &&
    typeof value.title === 'string' &&
    'price' in value &&
    typeof value.price === 'number'
  )
}

function isProductArray(value: unknown): value is Product[] {
  return Array.isArray(value) && value.every(isProduct)
}

const products = ref<Product[]>([])
const isLoading = ref(false)
const errorMessage = ref<string | null>(null)
let controller: AbortController | undefined

async function loadProducts() {
  controller?.abort()
  const requestController = new AbortController()
  controller = requestController

  isLoading.value = true
  errorMessage.value = null

  try {
    const response = await fetch('/api/products', {
      signal: requestController.signal
    })

    if (!response.ok) {
      throw new Error('Не удалось загрузить каталог')
    }

    const payload: unknown = await response.json()

    if (!isProductArray(payload)) {
      throw new Error('Сервер вернул данные неизвестного формата')
    }

    products.value = payload
  } catch (cause: unknown) {
    if (cause instanceof Error && cause.name === 'AbortError') {
      return
    }

    errorMessage.value =
      cause instanceof Error ? cause.message : 'Неизвестная ошибка'
  } finally {
    if (controller === requestController) {
      isLoading.value = false
    }
  }
}

onMounted(loadProducts)

onUnmounted(() => {
  controller?.abort()
})
</script>

<template>
  <section>
    <p v-if="isLoading">Загрузка...</p>
    <p v-else-if="errorMessage">{{ errorMessage }}</p>
    <p v-else-if="products.length === 0">Каталог пока пуст.</p>

    <ul v-else>
      <li v-for="product in products" :key="product.id">
        {{ product.title }} — {{ product.price }}
      </li>
    </ul>

    <button type="button" @click="loadProducts" :disabled="isLoading">
      Повторить загрузку
    </button>
  </section>
</template>
```

В этом примере:

* ответ проверяется через **response.ok**;
* JSON сначала имеет тип **unknown**;
* type guard проверяет реальную форму данных;
* отменённый запрос не показывается как обычная ошибка;
* запрос отменяется при размонтировании компонента.

## 3. Отмена запросов и гонки

При смене параметра или размонтировании компонента устаревший запрос может стать ненужным. Используйте **AbortController**. При быстром поиске также применяют debounce.

Если новый запрос запускается до завершения предыдущего, важно не допустить, чтобы старый ответ перезаписал более актуальные данные. Отмена предыдущего запроса — один из способов решить эту проблему.

## 4. Слой API

Не разбрасывайте одинаковые URL, заголовки и обработку ошибок по компонентам. Вынесите запросы в отдельные функции или API-модули.

```ts
export async function getProducts(signal?: AbortSignal): Promise<unknown> {
  const response = await fetch('/api/products', { signal })

  if (!response.ok) {
    throw new Error('Products request failed')
  }

  return response.json()
}
```

Функция возвращает **unknown**, потому что тип ответа нельзя гарантировать только на основании клиентского кода. Runtime-проверку можно выполнять в API-слое, чтобы компоненты получали уже проверенную модель.

## 5. CORS и секреты

CORS — политика браузера, регулирующая доступ к ответам другого origin. Не пытайтесь «исправить» CORS установкой **mode: 'no-cors'**: ответ станет opaque и его нельзя нормально прочитать. Настройте серверные заголовки или используйте собственный backend/proxy.

Не помещайте приватные API-ключи в клиентский код: всё, что отправляется браузеру, доступно пользователю.

## Практика

Сделайте экран каталога с загрузкой, ошибкой, пустым состоянием и повторной попыткой. Добавьте поиск с debounce, runtime-валидацию и отмену предыдущего запроса.

## Частые ошибки

* Не проверять **response.ok**.
* Считать TypeScript assertion проверкой API-ответа.
* Не обрабатывать отмену запросов.
* Показывать пустой экран во время загрузки.
* Хранить секреты в клиентском bundle.
* Не учитывать гонку ответов при быстром изменении параметров.

## Контрольные вопросы

1. Почему fetch не отклоняет Promise при HTTP 404?
2. Что делает AbortController?
3. Для чего нужна runtime-валидация?
4. Что такое CORS?
5. Почему API-ключ нельзя считать секретным во frontend?
6. Зачем отменять предыдущий запрос при новом поиске?

## Чек-лист

* [ ] Отображаю все состояния запроса.
* [ ] Проверяю **response.ok**.
* [ ] Валидирую JSON во время выполнения.
* [ ] Обрабатываю ошибки и отмену.
* [ ] Отделяю API-клиент от UI.
* [ ] Не храню секреты в клиентском коде.
