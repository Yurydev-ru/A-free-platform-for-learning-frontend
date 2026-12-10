# Vue Router и маршрутизация

## Зачем нужен роутер

Vue Router связывает URL с компонентами представлений. Он позволяет создавать SPA с отдельными страницами, параметрами маршрута, вложенными layout и навигационными guards.

## Установка и подключение

Если Router не был выбран при создании проекта:

```bash
npm install vue-router
```

```ts
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '@/views/HomeView.vue'
import ProductView from '@/views/ProductView.vue'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    {
      path: '/products/:id',
      name: 'product',
      component: ProductView,
      props: true,
    },
  ],
})

export default router
```

Подключение:

```ts
// src/main.ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

В корневом компоненте разместите `<RouterView />`, а для ссылок используйте `<RouterLink>`.

## Динамические параметры

Маршрут `/products/:id` содержит параметр. При `props: true` значение можно получить как prop страницы:

```vue
<script setup lang="ts">
defineProps<{ id: string }>()
</script>

<template>
  <h1>Товар: {{ id }}</h1>
</template>
```

## Программная навигация

```ts
import { useRouter } from 'vue-router'

const router = useRouter()

function openProduct(id: string) {
  router.push({ name: 'product', params: { id } })
}
```

Для замены текущей записи используйте `replace`. Для перехода назад — `router.back()`.

## Query-параметры

Query-параметры подходят для фильтров, сортировки и поискового запроса: `/products?category=coffee&page=2`. Их удобно синхронизировать с состоянием страницы, чтобы ссылку можно было сохранить и отправить.

## Navigation guards

Guards позволяют проверять переходы. Например, можно направить пользователя на страницу входа, если маршрут требует авторизации. Проверка на клиенте — это UX-механизм, а не защита данных: сервер всё равно обязан проверять права доступа.

```ts
import { useAuthStore } from '@/stores/auth'

router.beforeEach(async (to) => {
  if (!to.meta.requiresAuth) return true

  const authStore = useAuthStore()
  await authStore.ensureSession()

  if (!authStore.isAuthenticated) {
    return {
      name: 'login',
      query: { redirect: to.fullPath },
    }
  }

  return true
})
```

В этом примере ensureSession() получает или обновляет состояние сессии через backend, например по защищённой cookie. Не считайте значение в Pinia доказательством доступа: пользователь может изменить клиентское состояние. Сервер обязан проверять сессию и права при каждом защищённом запросе. Не используйте localStorage как хранилище чувствительного access token без отдельного анализа угроз.

Поскольку guard обращается к Pinia store, установите Pinia до Vue Router и до начала первой навигации:

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

const app = createApp(App)

app.use(createPinia())
app.use(router)
app.mount('#app')
```

Если вызываете store вне контекста приложения, передайте экземпляр Pinia явно: `useAuthStore(pinia)`. Это особенно важно в тестах и при SSR, где нельзя случайно разделить состояние разных запросов.

## Практика

Создайте маршруты:

* главная;
* каталог;
* детальная страница товара с параметром id;
* страница 404.

Добавьте query-параметр для фильтра категории и именованные переходы.

## Ошибки

* Использовать обычные anchor для внутренних переходов без причины.
* Хранить состояние фильтров только локально, если оно должно попадать в URL.
* Считать route guard полноценной авторизацией.
* Не обрабатывать неизвестные маршруты.

## Контрольные вопросы

1. Что такое RouterView?
2. Чем RouterLink отличается от обычной ссылки?
3. Для чего нужны params и query?
4. Когда применять beforeEach?
5. Почему сервер должен повторно проверять доступ?

## Чек-лист

* [ ] Настроил Vue Router.
* [ ] Использую именованные маршруты.
* [ ] Передаю параметры и query.
* [ ] Добавил 404.
* [ ] Понимаю ограничения клиентских guards.
