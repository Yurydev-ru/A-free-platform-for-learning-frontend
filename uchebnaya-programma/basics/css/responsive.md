# Адаптивная вёрстка и mobile-first

## Responsive design

Адаптивная вёрстка подстраивает интерфейс под доступное пространство, тип ввода и возможности устройства. Цель — сохранить доступность контента и удобство взаимодействия, а не просто уменьшить элементы.

## Viewport

В HTML укажите:

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

Без этой настройки мобильный браузер может использовать виртуальную ширину страницы, и media queries будут вести себя неожиданно.

## Mobile-first

Сначала задаются стили для узкого экрана, затем добавляются улучшения для широкого:

```css
.page {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}
@media (min-width: 48rem) {
  .page {
    grid-template-columns: 16rem minmax(0, 1fr);
    gap: 2rem;
  }
}
```

## Breakpoints

Не выбирайте точки только по названиям устройств. Добавляйте breakpoint там, где композиция перестаёт работать: навигация не помещается, строка слишком длинная, карточки сжимаются.

Ориентиры для старта: 30rem, 48rem, 64rem. Это не стандарт и не обязательные значения.

## Гибкие контейнеры и типографика

```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

## Container queries

Media queries реагируют на viewport, container queries — на размер контейнера компонента.

```css
.card-list { container-type: inline-size; }
.card { display: grid; grid-template-columns: 1fr; }
@container (min-width: 34rem) {
  .card { grid-template-columns: 10rem minmax(0, 1fr); }
}
```

Это полезно для компонентов, которые размещаются в разных по ширине областях.

## Медиа

```css
img, video {
  max-width: 100%;
  height: auto;
}
.media {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}
.media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

Для выбора разных файлов изображений используйте HTML picture и srcset.

## Доступность

* Не скрывайте важные функции на маленьком экране.
* Учитывайте touch-взаимодействие и отсутствие hover.
* Для hover-эффектов проверяйте `@media (hover: hover)`.
* Учитывайте `prefers-reduced-motion`.
* Не блокируйте увеличение страницы.

## Практика

Сверстайте страницу и проверьте ширины 320, 468, 768, 1024 и 1440 CSS px. Проверяйте горизонтальную прокрутку, фокус, размеры интерактивных целей, переносы текста и доступность контента.

## Контрольные вопросы

1. Что означает mobile-first?
2. Когда вводить breakpoint?
3. Чем container query отличается от media query?
4. Для чего нужен meta viewport?
5. Как проверить интерфейс без hover?

## Чек-лист

* [ ] Понимаю mobile-first подход.
* [ ] Выбираю breakpoints по содержимому, а не по названиям устройств.
* [ ] Использую гибкие контейнеры и clamp().
* [ ] Различаю media queries и container queries.
* [ ] Проверяю интерфейс на узких экранах и без hover.
