# Введение в SCSS

## Sass и SCSS

Sass — CSS-препроцессор. SCSS — его синтаксис, совместимый с обычным CSS. Компилятор преобразует SCSS в CSS, который понимает браузер.

SCSS помогает организовать большие таблицы стилей, повторно использовать логику и строить дизайн-токены. Он не заменяет CSS и не отменяет понимание каскада.

## Переменные

```scss
$color-primary: #315efb;
$space-md: 1rem;
.button {
  color: white;
  background: $color-primary;
  padding: $space-md;
}
```

Sass-переменные вычисляются при компиляции. Для тем, меняющихся в браузере, лучше подходят CSS custom properties.

## Вложенность

```scss
.card {
  padding: 1.5rem;
  &__title { font-size: 1.25rem; }
  &:hover { transform: translateY(-2px); }
}
```

`&` ссылается на внешний селектор. Не создавайте чрезмерную вложенность: итоговый CSS становится длиннее, специфичность растёт.

## Модули @use и @forward

```scss
// _tokens.scss
$radius-md: .75rem;

// _index.scss
@forward "tokens";

// component.scss
@use "../tokens" as tokens;
.card { border-radius: tokens.$radius-md; }
```

`@use` подключает модуль с namespace, `@forward` переэкспортирует его API. Это лучше устаревшего глобального `@import`.

## Миксины

```scss
@mixin focus-ring($color: royalblue) {
  outline: 2px solid $color;
  outline-offset: 3px;
}
.button:focus-visible { @include focus-ring; }
```

Миксины подходят для повторяющихся наборов деклараций с параметрами.

## Функции

```scss
@use "sass:math";
@function rem($pixels, $base: 16) {
  @return math.div($pixels, $base) * 1rem;
}
.title { font-size: rem(32); }
```

Функция возвращает значение, миксин генерирует набор деклараций.

## Циклы

```scss
@for $i from 1 through 4 {
  .u-gap-#{$i} { gap: $i * .25rem; }
}
```

Генерируйте только реально нужные утилиты: чрезмерный CSS усложняет поддержку.

## Практика

Создайте `_tokens.scss`, `_mixins.scss`, `_functions.scss` и `main.scss`. Подключите модули через @use/@forward. Соберите кнопку и карточку, используя SCSS для структуры и CSS custom properties для темы.

## Контрольные вопросы

* Чем SCSS отличается от CSS?
* Когда использовать Sass variable, а когда custom property?
* Для чего нужны @use и @forward?
* Чем миксин отличается от функции?
* Почему чрезмерная вложенность вредна?

## Чек-лист

* [ ] Различаю Sass и SCSS.
* [ ] Использую переменные, миксины и функции по назначению.
* [ ] Подключаю модули через @use и @forward.
* [ ] Не создаю чрезмерную вложенность.
* [ ] Различаю Sass variables и CSS custom properties.
