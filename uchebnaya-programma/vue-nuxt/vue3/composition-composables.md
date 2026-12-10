# Composition API и composables

## Зачем нужен Composition API

Composition API позволяет группировать код по функциональности, а не только по опциям компонента. Он особенно полезен, когда компонент содержит несколько независимых сценариев: поиск, загрузку, пагинацию, состояние формы.

В Vue 3 Composition API обычно используют вместе с `<script setup>`.

## Логика внутри setup

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'

const query = ref('')
const products = ref([
  { id: '1', name: 'Кофе' },
  { id: '2', name: 'Чай' },
])

const filteredProducts = computed(() =>
  products.value.filter(product =>
    product.name.toLowerCase().includes(query.value.toLowerCase()),
  ),
)
</script>
```

## Что такое composable

Composable — функция, которая использует Composition API для инкапсуляции и повторного использования состояния или логики. По соглашению имя начинается с `use`: `useCounter`, `useProducts`, `useDebounce`.

```ts
// src/composables/useCounter.ts
import { computed, ref } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubled = computed(() => count.value * 2)

  function increment() {
    count.value += 1
  }

  function reset() {
    count.value = initialValue
  }

  return { count, doubled, increment, reset }
}
```

Использование в компоненте:

```ts
const { count, doubled, increment } = useCounter(5)
```

Каждый вызов composable обычно создаёт собственное состояние. Если состояние должно быть общим для всех потребителей, явно используйте модульное singleton-состояние или Pinia, учитывая SSR-изоляцию.

## Разделение ответственности

Хороший composable:

* решает одну логическую задачу;
* имеет понятные входные параметры;
* возвращает минимальный публичный API;
* очищает подписки и таймеры;
* не привязан к конкретной разметке.

Не выносите функцию в composable только ради сокращения файла.

## Composable с побочным эффектом

```ts
import { onMounted, onUnmounted, ref } from 'vue'

export function useWindowWidth() {
  const width = ref(0)

  function update() {
    width.value = window.innerWidth
  }

  onMounted(() => {
    update()
    window.addEventListener('resize', update)
  })

  onUnmounted(() => {
    window.removeEventListener('resize', update)
  })

  return { width }
}
```

Такой composable зависит от браузерного API и должен вызываться в контексте компонента. Для SSR-проектов обращение к `window` нужно выполнять только на клиенте.

## Организация файлов

```
src/
├── components/
├── composables/
│   ├── useCounter.ts
│   └── useWindowWidth.ts
├── views/
└── stores/
```

В больших проектах группируйте composables по доменам, когда это улучшает поиск и навигацию.

## Практика

Создайте `useSearch`, который принимает список и возвращает query, filteredItems и clearSearch. Затем создайте `useLocalStorage` с синхронизацией состояния и обработкой ошибок доступа к хранилищу.

## Ошибки

* Делать composable глобальным хранилищем без необходимости.
* Возвращать слишком много внутренних деталей.
* Не очищать listeners и таймеры.
* Использовать browser API на сервере.
* Скрывать сложные зависимости за неочевидным названием.

## Контрольные вопросы

1. Какую проблему решает Composition API?
2. Что такое composable?
3. Как отличить локальное состояние от общего?
4. Почему composable должен очищать подписки?
5. Как учитывать SSR?

## Чек-лист

* [ ] Группирую логику по сценариям.
* [ ] Создаю повторно используемые composables.
* [ ] Определяю границы состояния.
* [ ] Учитываю cleanup и SSR.
