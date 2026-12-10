# Slots, provide/inject и жизненный цикл

## Slots

Slots позволяют родителю передать компоненту содержимое шаблона. Это полезно для универсальных контейнеров, модальных окон, карточек и layout-компонентов.

```vue
<!-- BasePanel.vue -->
<template>
  <section class="panel">
    <header v-if="$slots.header">
      <slot name="header" />
    </header>
    <div class="panel__body">
      <slot />
    </div>
    <footer v-if="$slots.footer">
      <slot name="footer" />
    </footer>
  </section>
</template>
```

Использование:

```vue
<BasePanel>
  <template #header>
    <h2>Профиль</h2>
  </template>

  <p>Основное содержимое</p>

  <template #footer>
    <button>Сохранить</button>
  </template>
</BasePanel>
```

Scoped slots позволяют дочернему компоненту передавать данные в шаблон слота родителя.

## provide и inject

Эта пара позволяет передавать значение от предка глубоко вложенным потомкам без прокидывания props через каждый промежуточный компонент.

```ts
// theme-key.ts — общий типизированный ключ
import type { InjectionKey, Ref } from 'vue'

export interface ThemeContext {
  theme: Ref<'light' | 'dark'>
}

export const themeKey: InjectionKey<ThemeContext> = Symbol('theme')
```

Предок предоставляет контекст внутри своего setup:

```vue
<!-- ThemeProvider.vue -->
<script setup lang="ts">
import { provide, ref } from 'vue'
import { themeKey } from './theme-key'

const theme = ref<'light' | 'dark'>('light')
provide(themeKey, { theme })
</script>

<template>
  <slot />
</template>
```

Потомок получает его внутри собственного setup:

```vue
<!-- ThemeToggle.vue -->
<script setup lang="ts">
import { inject } from 'vue'
import { themeKey } from './theme-key'

const context = inject(themeKey)

if (!context) {
  throw new Error('ThemeProvider is missing')
}

function toggleTheme() {
  context.theme.value = context.theme.value === 'light' ? 'dark' : 'light'
}
</script>

<template>
  <button @click="toggleTheme">
    Тема: {{ context.theme.value }}
  </button>
</template>
```

provide() и inject() должны вызываться синхронно внутри setup-контекста. Если зависимость необязательна, задайте default value вместо выбрасывания ошибки.

Не используйте provide/inject как замену Pinia для всего состояния приложения.

В реальном приложении provide вызывается в setup предка, inject — в setup потомка. Для необязательной зависимости предусмотрите значение по умолчанию или обработайте отсутствие контекста.

Не используйте provide/inject как замену Pinia для всего состояния приложения.

## Жизненный цикл

Ключевые хуки Composition API:

* `onBeforeMount` и `onMounted`;
* `onBeforeUpdate` и `onUpdated`;
* `onBeforeUnmount` и `onUnmounted`;
* `onErrorCaptured`.

Пример подключения внешнего события:

```ts
import { onMounted, onUnmounted } from 'vue'

function handleResize() {
  console.log(window.innerWidth)
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
```

DOM доступен после монтирования. Не обращайтесь к нему во время SSR-кода или до mount без проверки среды.

## Template refs

Для доступа к DOM-элементу используйте template ref:

```vue
<script setup lang="ts">
import { onMounted, useTemplateRef } from 'vue'

const input = useTemplateRef<HTMLInputElement>('search')

onMounted(() => input.value?.focus())
</script>

<template>
  <input ref="search" />
</template>
```

`useTemplateRef()` доступен в Vue 3.5+. В более ранних версиях применяйте `ref<HTMLInputElement | null>(null)`.

## Практика

1. Создайте универсальный Panel с header/default/footer slots.
2. Создайте контекст темы через provide/inject.
3. Подключите обработчик resize и корректно удалите его.
4. Автоматически фокусируйте поле поиска после монтирования.

## Ошибки

* Не удалять глобальные event listeners.
* Обращаться к DOM до монтирования.
* Использовать lifecycle hooks вне setup-контекста.
* Создавать неявные зависимости через provide/inject без типизированного ключа.

## Контрольные вопросы

1. Чем slot отличается от props?
2. Когда нужны scoped slots?
3. Для чего предназначены provide/inject?
4. Когда DOM доступен через template ref?
5. Почему нужно очищать ресурсы при unmount?

## Чек-лист

* [ ] Использую именованные и default slots.
* [ ] Понимаю scoped slots.
* [ ] Типизирую InjectionKey.
* [ ] Управляю жизненным циклом и очисткой ресурсов.
* [ ] Работаю с DOM через template refs.
