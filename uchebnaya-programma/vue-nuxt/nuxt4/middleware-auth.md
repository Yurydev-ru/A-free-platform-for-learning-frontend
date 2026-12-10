---
description: >-
  Route middleware, server middleware, навигационные проверки и обязательная
  серверная авторизация.
---

# Middleware и контроль доступа

## Цель урока

Различать клиентские route middleware и серверные middleware, а также понимать, почему защита маршрута в интерфейсе не заменяет авторизацию на сервере.

## 1. Route middleware

Route middleware выполняется при навигации между страницами Nuxt. Оно подходит для проверки условий перехода и перенаправления пользователя.

Файлы находятся в **app/middleware**:

* **auth.ts** — именованный middleware;
* **auth.global.ts** — глобальный middleware;
* inline middleware — объявляется в метаданных страницы.

## 2. Именованный middleware

```ts
// app/middleware/auth.ts
export default defineNuxtRouteMiddleware(async () => {
  const { data: user, error } = await useFetch('/api/session')

  if (error.value || !user.value) {
    return navigateTo('/login')
  }
})
```

Подключение на странице:

```vue
<script setup lang="ts">
definePageMeta({
  middleware: 'auth'
})
</script>
```

В реальном приложении endpoint **/api/session** должен проверять серверную сессию и возвращать минимальные сведения о пользователе.

## 3. Server middleware

Файлы в **server/middleware** выполняются на сервере при обработке входящих HTTP-запросов. Они могут добавлять request context, выполнять логирование и общие проверки.

Не путайте server middleware с route middleware: у них разные задачи и жизненный цикл.

## 4. Аутентификация и авторизация

* **Аутентификация** отвечает на вопрос «кто пользователь?».
* **Авторизация** отвечает на вопрос «что этому пользователю разрешено?».

Route middleware улучшает UX: не показывает закрытую страницу неавторизованному пользователю. Но запрос к API можно отправить напрямую, минуя интерфейс.

Поэтому каждый защищённый server endpoint обязан самостоятельно проверять сессию и права доступа.

## 5. Проверка ролей

Проверяйте права рядом с серверной операцией:

```ts
export default defineEventHandler(async (event) => {
  const user = await requireUserSession(event)

  if (!user.roles.includes('admin')) {
    throw createError({
      statusCode: 403,
      statusMessage: 'Forbidden'
    })
  }

  return { ok: true }
})
```

Это иллюстрация серверной проверки. Функция **requireUserSession** должна быть реализована или предоставлена выбранным модулем авторизации. Не копируйте её как встроенный Nuxt API без установки соответствующего решения.

## 6. Сессии и cookies

Для production-аутентификации используйте проверенную session/auth библиотеку или собственную серверную реализацию с безопасными cookies. Учитывайте:

* **HttpOnly** — запрет чтения cookie из JavaScript;
* **Secure** — отправка cookie только по HTTPS;
* **SameSite** — ограничение cross-site отправки;
* срок жизни, обновление и отзыв сессии;
* CSRF-модель для state-changing запросов.

Не храните долгоживущие access tokens в localStorage без серьёзного анализа рисков.

## Практика

1. Создайте страницу входа и защищённую страницу профиля.
2. Добавьте route middleware для перенаправления.
3. Создайте server endpoint для проверки сессии.
4. Защитите серверную операцию независимо от route middleware.
5. Проверьте прямой вызов endpoint без авторизации.

## Частые ошибки

* Считать route middleware полноценной защитой API.
* Проверять роль только в компоненте.
* Использовать localStorage как единственное хранилище сессии.
* Путать аутентификацию и авторизацию.
* Возвращать приватные данные до проверки прав.

## Контрольные вопросы

1. Чем route middleware отличается от server middleware?
2. Что такое аутентификация?
3. Что такое авторизация?
4. Почему API должен проверять права самостоятельно?
5. Для чего нужны HttpOnly и Secure?

## Чек-лист

* [ ] Создаю именованный route middleware.
* [ ] Различаю app и server middleware.
* [ ] Проверяю сессию на сервере.
* [ ] Проверяю права доступа рядом с endpoint.
* [ ] Понимаю базовые cookie security flags.
