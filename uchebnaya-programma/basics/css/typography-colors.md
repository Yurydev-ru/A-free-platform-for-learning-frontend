# Цвета и типографика

## Цветовые модели

```css
.palette {
  color: #202124;                 /* HEX */
  background: rgb(245 246 248);   /* RGB */
  border-color: hsl(220 12% 80%); /* HSL */
}
.overlay { background: rgb(0 0 0 / 0.55); }
```

Для интерфейсов полезно хранить значения в переменных, а не повторять hex-коды по всему проекту.

## CSS custom properties

```css
:root {
  --color-text: #202124;
  --color-surface: #fff;
  --color-primary: #315efb;
  --radius-card: 1rem;
}
[data-theme="dark"] {
  --color-text: #f4f5f7;
  --color-surface: #17191e;
}
.card {
  color: var(--color-text);
  background: var(--color-surface);
  border-radius: var(--radius-card);
}
```

Custom properties участвуют в каскаде и могут наследоваться. Они существуют в итоговом CSS и могут изменяться во время работы страницы.

## Шрифты

```css
body {
  font-family: Inter, system-ui, sans-serif;
}
@font-face {
  font-family: "Interface";
  src: url("/fonts/interface-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

Задавайте запасные семейства. Для локального шрифта указывайте корректный формат и начертание. `font-display: swap` позволяет показать запасной шрифт до загрузки веб-шрифта.

## Типографическая система

```css
.article {
  font-size: 1rem;
  line-height: 1.6;
  font-weight: 400;
  letter-spacing: .01em;
  color: var(--color-text);
}
.article h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  line-height: 1.1;
  font-weight: 700;
}
```

Основной текст часто хорошо читается при line-height около 1.5–1.7, крупные заголовки обычно плотнее. Это отправные ориентиры, а не универсальные нормы.

Важные свойства: `font-size`, `font-family`, `font-weight`, `line-height`, `letter-spacing`, `text-align`, `text-decoration`.

## Длина строки и контраст

```css
.prose {
  max-width: 68ch;
  line-height: 1.65;
}
```

Ограничение через ch помогает избежать чрезмерно длинных строк. Проверяйте контраст текста и фона, масштабирование и читаемость на реальных устройствах.

## Практика

Создайте шкалу body, h1, h2, h3 и caption. Вынесите цвета в custom properties, сделайте светлую и тёмную тему через data-theme, проверьте контраст и переносы длинных заголовков.

## Контрольные вопросы

1. Какие способы задания цвета знаете?
2. Чем custom properties отличаются от Sass variables?
3. Зачем нужен font-display?
4. Как line-height влияет на читаемость?
5. Зачем ограничивать длину строки?

## Чек-лист

* [ ] Выбираю цветовые значения с учётом контраста.
* [ ] Использую относительные единицы и fluid typography там, где это оправдано.
* [ ] Настраиваю line-height и длину строки для чтения.
* [ ] Разделяю font-weight, font-size и line-height.
* [ ] Проверяю текст при увеличении масштаба и на мобильном экране.
