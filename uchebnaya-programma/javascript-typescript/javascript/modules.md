# ES-модули и организация кода

## Зачем нужны модули

Модуль разделяет приложение на файлы с явным API. Это упрощает повторное использование, тестирование, сопровождение и управление зависимостями.

В браузере подключайте entry point как модуль:

```html
<script type="module" src="./js/main.js"></script>
```

Модули выполняются в strict mode, имеют собственную область видимости и загружаются с defer-поведением.

## Named exports

```js
// math.js
export const sum = (a, b) => a + b;
export const multiply = (a, b) => a * b;
```

Импорт:

```js
import { sum, multiply } from "./math.js";
console.log(sum(2, 3));
```

Можно переименовать импорт через as.

## Default export

```js
// formatter.js
export default function formatPrice(value) {
  return new Intl.NumberFormat("ru-RU", {
    style: "currency",
    currency: "RUB",
  }).format(value);
}
```

```js
import formatPrice from "./formatter.js";
```

У модуля может быть один default export. Named exports могут быть множественными.

## Реэкспорт

```js
// utils/index.js
export { sum, multiply } from "./math.js";
export { default as formatPrice } from "./formatter.js";
```

Barrel-файл может упростить импорты, но не создавайте лишние уровни переэкспорта без необходимости.

## Пример структуры

```
src/
├── main.js
├── data/
│   └── products.js
├── services/
│   └── products-api.js
├── utils/
│   ├── format-price.js
│   └── index.js
└── ui/
    └── render-products.js
```

Разделяйте код по ответственности: данные, работа с сетью, форматирование и отображение интерфейса — разные задачи.

## Динамический импорт

```js
const module = await import("./heavy-feature.js");
module.init();
```

Динамический import возвращает Promise и помогает загружать код по требованию. Сборщики могут использовать его для code splitting.

## Практика

Разделите приложение каталога на модули: API, форматирование, рендеринг и точка входа. Используйте named и default exports, проверьте пути импортов и отсутствие циклических зависимостей.

## Контрольные вопросы

1. Зачем нужны ES-модули?
2. Чем named export отличается от default export?
3. Что делает type="module"?
4. Для чего нужен динамический import?
5. Почему модули помогают поддерживать архитектуру?

## Чек-лист

* [ ] Использую export и import.
* [ ] Различаю named и default exports.
* [ ] Организую код по ответственности модулей.
* [ ] Понимаю относительные пути импорта.
* [ ] Избегаю циклических зависимостей.
