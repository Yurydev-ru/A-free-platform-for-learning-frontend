---
description: >-
  Применяем TypeScript в Vue 3: script setup, props, emits, refs, computed,
  slots и composables.
---

# TypeScript с Vue 3

## 1. Подготовка Vue-проекта

Для Vue 3 используйте Single File Components и Composition API. TypeScript включается атрибутом lang="ts":

```vue
<script setup lang="ts">
const title: string = 'Каталог'
</script>

<template>
  <h1>{{ title }}</h1>
</template>
```

В IDE используйте Vue Language Tools (Vue - Official). Для проверки SFC-файлов применяется vue-tsc. Сам tsc не выполняет полноценную проверку шаблонов Vue.

## 2. Типизация props

Предпочтительно использовать type-based declaration:

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  disabled?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  disabled: false
})
</script>

<template>
  <section :aria-disabled="props.disabled">
    <h2>{{ props.title }}</h2>
    <span>{{ props.count }}</span>
  </section>
</template>
```

defineProps — compiler macro, его не нужно импортировать. withDefaults задаёт значения по умолчанию. Для массивов и объектов с withDefaults используйте фабрику-функцию, чтобы экземпляры компонентов не разделяли один изменяемый объект.

В современных Vue можно также использовать деструктуризацию props с defaults. Выбирайте синтаксис, поддерживаемый версией Vue и настройками проекта.

## 3. Типизация emits

```vue
<script setup lang="ts">
const emit = defineEmits<{
  select: [id: number]
  close: []
}>()

function chooseProduct(id: number): void {
  emit('select', id)
}
</script>
```

События компонента — часть его публичного API. Явно описывайте названия и payload, чтобы родительские компоненты получали автодополнение и проверку типов.

## 4. ref и computed

```ts
import { computed, ref } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2)

const selectedId = ref<number | null>(null)
```

Тип ref обычно выводится из начального значения. Явный generic полезен для union или начального отсутствующего значения.

```ts
interface Product {
  id: number
  title: string
}

const products = ref<Product[]>([])
```

computed выводит тип по результату getter. Не указывайте generic без необходимости, но используйте его, когда он делает контракт понятнее или предотвращает слишком широкий inference.

## 5. События в DOM

```ts
function onInput(event: Event): void {
  const target = event.target

  if (target instanceof HTMLInputElement) {
    console.log(target.value)
  }
}
```

В шаблоне:

```vue
<template>
  <input type="text" @input="onInput" />
</template>
```

Типизируйте реальные DOM-события, а не используйте any для параметров обработчика.

## 6. Template refs

```vue
<script setup lang="ts">
import { useTemplateRef, onMounted } from 'vue'

const searchInput = useTemplateRef<HTMLInputElement>('searchInput')

onMounted(() => {
  searchInput.value?.focus()
})
</script>

<template>
  <input ref="searchInput" type="search" />
</template>
```

В актуальных версиях Vue и Vue Language Tools статические template refs могут выводиться автоматически. Generic остаётся полезен для сложных и динамических случаев. Значение ref может быть null до монтирования или после условного удаления элемента.

## 7. Типизация composables

Composables должны иметь понятные входные и выходные контракты:

```ts
import { computed, ref } from 'vue'

interface Product {
  id: number
  title: string
  price: number
}

export function useProductSearch(initial: Product[] = []) {
  const products = ref<Product[]>(initial)
  const query = ref('')

  const filteredProducts = computed(() => {
    const normalized = query.value.trim().toLowerCase()

    return products.value.filter((product) =>
      product.title.toLowerCase().includes(normalized)
    )
  })

  return {
    products,
    query,
    filteredProducts
  }
}
```

Не скрывайте реактивность без причины: возвращайте ref/computed, чтобы потребитель понимал, какие значения реактивны.

## 8. Provide и inject

Для типобезопасной передачи контекста используйте InjectionKey:

```ts
import type { InjectionKey, Ref } from 'vue'

export interface Session {
  userId: string
}

export const sessionKey: InjectionKey<Ref<Session | null>> =
  Symbol('session')
```

Provider передаёт значение через provide, потребитель читает через inject. Результат inject может быть undefined, если значение не предоставлено. Обработайте этот сценарий или задайте fallback.

## 9. Типы компонентов и слотов

Для типизированных slots можно применять defineSlots:

```vue
<script setup lang="ts">
defineSlots<{
  default(props: { productCount: number }): unknown
}>()
</script>

<template>
  <slot :product-count="5" />
</template>
```

Используйте типизацию слотов, когда компонент предоставляет содержательный API для дочернего содержимого.

## Практика

Создайте ProductCard.vue:

1. Props: product, selected и необязательный badge.
2. Emit: select с product.id.
3. Выведите цену и название.
4. Добавьте composable useProductSearch.
5. Создайте ref для input и фокусируйте его при монтировании.
6. Проверьте отсутствие неявного any.

## Частые ошибки

* Использовать runtime- и type-based props одновременно.
* Забывать, что props не должны изменяться дочерним компонентом.
* Не учитывать null у template refs.
* Возвращать из composable обычные значения там, где нужна реактивность.
* Проверять SFC только командой tsc вместо vue-tsc или инструментов проекта.

## Контрольные вопросы

1. Для чего нужен lang="ts"?
2. Как описать props и emits?
3. Когда нужен generic у ref?
4. Почему template ref может быть null?
5. Для чего нужна InjectionKey?

## Чек-лист

* [ ] Типизирую props и emits.
* [ ] Уверенно работаю с ref и computed.
* [ ] Типизирую DOM-события.
* [ ] Проверяю template refs.
* [ ] Пишу composables с понятными контрактами.
