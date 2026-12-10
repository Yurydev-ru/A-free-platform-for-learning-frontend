---
description: >-
  Подключение глобальных стилей, различие assets и public, SCSS modules, CSS
  custom properties и BEM.
---

# Стили, assets и SCSS-архитектура

## Цель урока

Подключить SCSS в Nuxt 4, разделить глобальные и компонентные стили и организовать дизайн-токены и темы.

## 1. Подключение SCSS

Установите Sass:

```bash
npm install -D sass
```

Создайте файл **app/assets/scss/main.scss** и подключите его через **nuxt.config.ts**:

```ts
export default defineNuxtConfig({
  css: ['~/assets/scss/main.scss']
})
```

В Nuxt 4 алиас **\~** по умолчанию указывает на каталог **app**.

## 2. Структура SCSS

```
app/assets/scss/
├── abstracts/
│   ├── _index.scss
│   ├── _mixins.scss
│   └── _functions.scss
├── tokens/
│   ├── _index.scss
│   ├── _colors.scss
│   ├── _spacing.scss
│   └── _typography.scss
├── base/
│   ├── _reset.scss
│   ├── _fonts.scss
│   └── _global.scss
├── layout/
│   ├── _container.scss
│   └── _grid.scss
├── components/
│   ├── _button.scss
│   └── _card.scss
└── main.scss
```

Это пример, а не обязательный стандарт Nuxt. Структура должна соответствовать масштабу приложения.

## 3. @use и @forward

Используйте современную модульную систему Sass:

```scss
// tokens/_colors.scss
$color-primary: #315efb;

// tokens/_index.scss
@forward 'colors';

// components/_button.scss
@use '../tokens' as tokens;

.button {
  background: tokens.$color-primary;
}
```

Не используйте устаревший глобальный **@import** для новых SCSS-модулей.

## 4. CSS custom properties и темы

Sass-переменные вычисляются при сборке. CSS custom properties существуют в браузере и могут изменяться во время выполнения:

```scss
:root {
  --color-text: #202124;
  --color-surface: #fff;
  --color-primary: #315efb;
}

[data-theme='dark'] {
  --color-text: #f4f5f7;
  --color-surface: #17191e;
}

.product-card {
  color: var(--color-text);
  background: var(--color-surface);
}
```

Используйте Sass для организации и генерации CSS, а CSS custom properties — для значений, которые должны меняться в runtime, например темы.

## 5. Глобальные и scoped стили

Глобальные стили подключают один раз: reset, базовую типографику, токены и общие правила.

Стили конкретного Vue-компонента можно ограничить через **scoped**:

```vue
<style scoped lang="scss">
.product-card {
  display: grid;
  gap: 1rem;

  &__title {
    font-weight: 700;
  }
}
</style>
```

Scoped не заменяет архитектуру глобальных токенов. Старайтесь не дублировать одну и ту же систему переменных в каждом компоненте.

## 6. BEM и компонентные стили

BEM разделяет блок, элемент и модификатор:

```scss
.product-card {
  &__title {
    font-weight: 700;
  }

  &__price {
    color: var(--color-primary);
  }

  &--featured {
    border-width: 2px;
  }
}
```

Не превращайте селекторы в точную копию всей вложенности HTML. Низкая специфичность упрощает поддержку.

## 7. assets и public

* **app/assets/** — ресурсы, которые обрабатывает сборщик и которые импортируются приложением.
* **public/** — файлы с фиксированными URL, доступные напрямую, например favicon и robots.txt.

Не помещайте в public файлы, которые должны оставаться приватными.

## Практика

1. Подключите глобальный **main.scss**.
2. Создайте tokens для цветов, типографики и spacing.
3. Реализуйте светлую и тёмную темы через **data-theme**.
4. Создайте компонент ProductCard со scoped SCSS.
5. Проверьте, что смена primary-цвета не требует редактирования каждого компонента.

## Частые ошибки

* Подключать один глобальный SCSS в каждом компоненте.
* Путать Sass variables и CSS custom properties.
* Использовать **@import** в новых модулях.
* Смешивать assets и public.
* Создавать чрезмерную вложенность и высокую специфичность.
* Считать scoped-стили полной заменой дизайн-токенов.

## Контрольные вопросы

1. Как подключить SCSS в Nuxt 4?
2. Чем assets отличается от public?
3. Для чего нужны @use и @forward?
4. Чем CSS custom properties отличаются от Sass variables?
5. Как scoped влияет на стили компонента?

## Чек-лист

* [ ] Подключаю SCSS через nuxt.config.
* [ ] Использую модульную систему Sass.
* [ ] Разделяю глобальные и компонентные стили.
* [ ] Применяю CSS custom properties для тем.
* [ ] Организую классы и токены последовательно.
