---
description: >-
  Обработка форм, клиентская и серверная проверка, runtime-схемы, защита данных
  и ошибки.
---

# Формы, runtime-валидация и безопасность

## Цель урока

Создавать формы с понятными состояниями и проверять данные на клиенте и сервере, не считая браузерную проверку защитой.

## 1. Форма как поток данных

Типичный поток:

```
Пользователь
   │ ввод
   ▼
HTML form + client validation
   │ submit
   ▼
Nuxt server API
   │ runtime validation
   ▼
Business logic
   │
   ▼
Database / external service
```

Клиентская проверка улучшает UX. Серверная проверка обязательна, потому что запрос можно отправить в обход интерфейса.

## 2. Форма в Vue

```vue
<script setup lang="ts">
const email = ref('')
const message = ref('')
const isSubmitting = ref(false)
const errorMessage = ref<string | null>(null)
const success = ref(false)

async function submitForm() {
  errorMessage.value = null
  success.value = false
  isSubmitting.value = true

  try {
    await $fetch('/api/contact', {
      method: 'POST',
      body: {
        email: email.value,
        message: message.value
      }
    })

    success.value = true
    email.value = ''
    message.value = ''
  } catch {
    errorMessage.value = 'Не удалось отправить сообщение.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <label for="email">Email</label>
    <input id="email" v-model="email" type="email" required>

    <label for="message">Сообщение</label>
    <textarea id="message" v-model="message" required></textarea>

    <p v-if="errorMessage" role="alert">{{ errorMessage }}</p>
    <p v-if="success" role="status">Сообщение отправлено.</p>

    <button type="submit" :disabled="isSubmitting">
      {{ isSubmitting ? 'Отправка…' : 'Отправить' }}
    </button>
  </form>
</template>
```

В production добавьте ограничения длины, понятные инструкции, доступные ошибки и защиту от повторной отправки.

## 3. Runtime-валидация

TypeScript-типы существуют на этапе разработки и не проверяют входящий JSON. Для проверки используйте type guards или schema library.

Пример с Zod:

```ts
import { z } from 'zod'

export const contactSchema = z.object({
  email: z.string().email(),
  message: z.string().trim().min(10).max(5000)
})

export type ContactInput = z.infer<typeof contactSchema>
```

Схема может использоваться на сервере. При повторном использовании на клиенте учитывайте размер bundle и доступность зависимостей в обоих окружениях.

## 4. Проверка на сервере

```ts
// server/api/contact.post.ts
import { contactSchema } from '~~/shared/schemas/contact'

export default defineEventHandler(async (event) => {
  const body: unknown = await readBody(event)
  const result = contactSchema.safeParse(body)

  if (!result.success) {
    throw createError({
      statusCode: 400,
      statusMessage: 'Invalid form data'
    })
  }

  // Сохранение или отправка выполняется серверной логикой.
  return { success: true }
})
```

Не возвращайте клиенту внутренние ошибки и stack trace. При необходимости сформируйте безопасный объект ошибок полей.

## 5. Безопасность форм

* Проверяйте все входящие значения на сервере.
* Ограничивайте размер тела запроса.
* Проверяйте права доступа и принадлежность ресурса пользователю.
* Защищайте state-changing операции от CSRF в соответствии с моделью сессии.
* Экранируйте пользовательский контент при выводе.
* Не используйте **v-html** для непроверенного содержимого.
* Не отправляйте приватные ключи в браузер.

## 6. UX состояний

У формы должны быть состояния:

* idle — готова к вводу;
* invalid — есть ошибки полей;
* submitting — отправка выполняется;
* success — операция завершена;
* error — сервер или сеть вернули ошибку.

Показывайте ошибки рядом с полями и связывайте их через доступные атрибуты, например **aria-describedby**.

## Практика

1. Создайте контактную форму.
2. Добавьте client-side проверки для удобства.
3. Создайте Zod-схему.
4. Проверьте тело на server endpoint.
5. Обработайте ошибки и состояние отправки.
6. Проверьте endpoint прямым HTTP-запросом с некорректными данными.

## Частые ошибки

* Полагаться только на браузерную validation.
* Считать тип TypeScript проверкой JSON.
* Возвращать stack trace пользователю.
* Не ограничивать размер и длину входных данных.
* Не проверять авторизацию для защищённых операций.

## Контрольные вопросы

1. Почему серверная валидация обязательна?
2. Чем type guard отличается от TypeScript interface?
3. Для чего нужна runtime-схема?
4. Какие состояния нужны форме?
5. Почему нельзя бездумно выводить HTML пользователя?

## Чек-лист

* [ ] Реализую форму с состояниями.
* [ ] Проверяю данные на сервере.
* [ ] Использую runtime-валидацию.
* [ ] Обрабатываю ошибки доступным способом.
* [ ] Учитываю CSRF, XSS и права доступа.
