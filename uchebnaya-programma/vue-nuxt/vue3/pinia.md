# Pinia и управление состоянием

## Когда нужно общее состояние

Локальное состояние принадлежит одному компоненту. Если данные нужны многим несвязанным компонентам — например, корзина, пользовательская сессия или настройки интерфейса — можно использовать глобальное хранилище.

Pinia — рекомендуемое хранилище состояния для Vue.

## Установка

```bash
npm install pinia
```

```ts
// src/main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

createApp(App).use(createPinia()).mount('#app')
```

## Setup Store

```ts
// src/stores/cart.ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

interface CartItem {
  id: string
  title: string
  price: number
  quantity: number
}

export const useCartStore = defineStore('cart', () => {
  const items = ref<CartItem[]>([])

  const totalQuantity = computed(() =>
    items.value.reduce((sum, item) => sum + item.quantity, 0),
  )

  const totalPrice = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0),
  )

  function addItem(product: Omit<CartItem, 'quantity'>) {
    const existing = items.value.find(item => item.id === product.id)

    if (existing) {
      existing.quantity += 1
    } else {
      items.value.push({ ...product, quantity: 1 })
    }
  }

  function clear() {
    items.value = []
  }

  return { items, totalQuantity, totalPrice, addItem, clear }
})
```

## Использование

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCartStore } from '@/stores/cart'

const cart = useCartStore()
const { totalQuantity, totalPrice } = storeToRefs(cart)
</script>

<template>
  <p>Позиций: {{ totalQuantity }}</p>
  <p>Сумма: {{ totalPrice }}</p>
  <button @click="cart.clear()">Очистить</button>
</template>
```

При деструктуризации реактивных state/getter используйте `storeToRefs`, иначе можно потерять реактивную связь. Actions можно извлекать напрямую.

## Разделение store

Не создавайте один огромный store. Разделяйте по предметным областям: `useAuthStore`, `useCartStore`, `useCatalogStore`. При этом не превращайте каждый компонент в отдельный store.

## Persistence

Pinia сама по себе не сохраняет состояние после перезагрузки. Сохранение в localStorage можно реализовать вручную или через проверенный плагин. Не храните чувствительные секреты в localStorage; учитывайте XSS и серверную модель сессии.

## SSR

В SSR-приложении store должен быть связан с конкретным экземпляром приложения/запроса. Не создавайте общее серверное состояние на уровне модуля, которое может протечь между пользователями. Nuxt интегрирует Pinia через модуль и управляет SSR-контекстом.

## Практика

Создайте cart store:

1. добавить товар;
2. увеличить и уменьшить количество;
3. удалить товар;
4. очистить корзину;
5. вычислить количество и сумму;
6. покрыть действия тестами.

## Ошибки

* Переносить в Pinia всё без разбора.
* Деструктурировать store без storeToRefs.
* Хранить токены и секреты в небезопасном хранилище.
* Делать singleton-состояние на сервере.
* Смешивать UI-логику и доменную логику в одном action.

## Контрольные вопросы

1. Когда нужен Pinia?
2. Чем state отличается от getter и action?
3. Для чего нужен storeToRefs?
4. Почему Pinia не сохраняет состояние автоматически?
5. Какие риски существуют в SSR?

## Чек-лист

* [ ] Создал Pinia store.
* [ ] Разделяю state, getters и actions.
* [ ] Использую storeToRefs.
* [ ] Выбираю глобальное состояние только при необходимости.
* [ ] Учитываю безопасность и SSR.
