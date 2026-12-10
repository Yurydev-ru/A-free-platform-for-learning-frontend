# TypeScript, тестирование и качество Vue-приложения

## Типизация компонентов

Vue 3 поддерживает TypeScript в SFC. Используйте `<script setup lang="ts">` и объявляйте контракт компонента:

```vue
<script setup lang="ts">
interface User {
  id: string
  name: string
}

defineProps<{
  user: User
  compact?: boolean
}>()

const emit = defineEmits<{
  select: [userId: string]
}>()
</script>
```

## Типизация ref и DOM

```ts
import { ref } from 'vue'

const user = ref<User | null>(null)
const input = ref<HTMLInputElement | null>(null)
```

Для коллекций указывайте тип элементов: `ref<Product[]>([])`. Это помогает избежать слишком широкого вывода типов из пустого массива.

## Проверка типов

Используйте официальный Vue TypeScript tooling: Vue - Official в VS Code и `vue-tsc` для проверки SFC и TypeScript из командной строки.

```bash
npm install -D vue-tsc typescript
npx vue-tsc --noEmit
```

TypeScript-компилятор не проверяет все шаблоны Vue так, как это делает vue-tsc. Добавьте проверку типов в CI.

## Тестирование

Базовые уровни:

* unit — чистые функции и composables;
* component — props, события, DOM и пользовательские сценарии;
* integration — взаимодействие нескольких частей приложения;
* e2e — критические пользовательские маршруты в браузере.

Для Vue-проектов часто используют Vitest, Vue Test Utils и Playwright для e2e.

## Пример компонентного теста

```ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'
import CounterButton from './CounterButton.vue'

describe('CounterButton', () => {
  it('увеличивает значение при нажатии', async () => {
    const wrapper = mount(CounterButton)

    await wrapper.get('button').trigger('click')

    expect(wrapper.text()).toContain('1')
  })
})
```

Тестируйте наблюдаемое поведение, а не внутренние детали реализации без необходимости.

## Доступность и качество

Проверяйте:

* семантические элементы;
* корректные label и accessible name;
* управление клавиатурой;
* видимый focus;
* контраст;
* отсутствие ошибок в консоли;
* типизацию и lint;
* адаптивность на основных ширинах.

## Практика

Добавьте TypeScript к компоненту карточки, напишите тест на событие добавления в корзину, настройте `vue-tsc --noEmit` и запустите проверки перед commit.

## Ошибки

* Использовать any вместо моделирования реального типа.
* Считать type assertion runtime-проверкой.
* Тестировать только snapshot и не проверять взаимодействие.
* Не запускать vue-tsc в CI.
* Игнорировать доступность.

## Контрольные вопросы

1. Для чего нужен vue-tsc?
2. Как типизировать props и emits?
3. Чем unit-тест отличается от e2e?
4. Что стоит проверять в компонентном тесте?
5. Почему доступность входит в качество интерфейса?

## Чек-лист

* [ ] Типизирую props, emits и refs.
* [ ] Проверяю SFC через vue-tsc.
* [ ] Тестирую поведение компонентов.
* [ ] Проверяю доступность и адаптивность.
* [ ] Добавил проверки в процесс разработки.
