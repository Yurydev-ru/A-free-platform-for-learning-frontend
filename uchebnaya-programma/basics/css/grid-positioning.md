# CSS Grid и позиционирование

## CSS Grid

Grid — двумерная layout-модель. Она управляет строками и колонками одновременно и подходит для сеток страниц, каталогов, дашбордов и галерей.

```css
.catalog {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem;
}
```

Единица `fr` — доля свободного пространства. `minmax(0, 1fr)` позволяет колонке сжиматься и уменьшает риск переполнения.

## Автоматическое число колонок

```css
.catalog {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
}
```

Grid размещает столько колонок, сколько помещается. `auto-fit` схлопывает пустые треки, `auto-fill` сохраняет зарезервированные треки.

## Именованные области

```css
.layout {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  grid-template-areas: "sidebar content";
}
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
```

## Grid или Flexbox?

| Задача                   | Подход     |
| ------------------------ | ---------- |
| Навигация в одну линию   | Flexbox    |
| Двумерная сетка карточек | Grid       |
| Сложная сетка страницы   | Grid       |
| Группа кнопок            | Flexbox    |
| Сложный компонент        | Комбинация |

Они дополняют друг друга, не нужно выбирать только одну технологию на проект.

## Position

```css
.parent { position: relative; }
.badge {
  position: absolute;
  top: .75rem;
  right: .75rem;
}
.sticky-header { position: sticky; top: 0; }
.dialog-backdrop { position: fixed; inset: 0; }
```

* static — обычное позиционирование.
* relative — сохраняет место в потоке и создаёт опорный контекст.
* absolute — исключается из потока и позиционируется относительно containing block.
* fixed — обычно привязан к viewport.
* sticky — закрепляется в пределах scroll-контейнера при достижении порога.

## z-index и stacking context

`z-index` действует внутри контекста наложения. Его могут создавать, например, позиционированные элементы с z-index, transform, opacity меньше 1 и другие свойства. Огромное число не гарантирует положение выше всех: дочерний stacking context ограничен родительским.

## Практика

Сделайте layout с sidebar и content на Grid, каталог с auto-fit, бейдж поверх изображения через absolute и sticky-шапку. Проверьте переполнение и stacking context.

## Контрольные вопросы

1. В чём отличие Grid от Flexbox?
2. Что означает fr?
3. Для чего grid-template-areas?
4. Чем absolute отличается от relative?
5. Почему z-index иногда не работает ожидаемым образом?

## Чек-лист

* [ ] Создаю сетку через grid-template-columns и rows.
* [ ] Понимаю fr, minmax, auto-fit и auto-fill.
* [ ] Использую grid-template-areas для макета.
* [ ] Различаю relative, absolute, fixed и sticky.
* [ ] Понимаю stacking context и ограничения z-index.
