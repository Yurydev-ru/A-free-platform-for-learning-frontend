# DOM и события браузера

## Что такое DOM

DOM (Document Object Model) — объектное представление HTML-документа. JavaScript может находить узлы, читать и изменять содержимое, атрибуты, классы и структуру.

## Поиск элементов

```js
const title = document.querySelector(".page-title");
const cards = document.querySelectorAll(".product-card");
const button = document.getElementById("add-button");
```

querySelector возвращает первый совпавший элемент или null. querySelectorAll возвращает статический NodeList.

## Изменение содержимого

```js
if (title) {
  title.textContent = "Каталог";
}

if (button) {
  button.setAttribute("aria-label", "Добавить товар");
  button.classList.add("is-active");
  button.classList.toggle("is-active");
}
```

Для обычного текста предпочитайте textContent. Не вставляйте пользовательские данные через innerHTML: это может привести к XSS, если строка содержит разметку или скрипт.

## Создание элементов

```js
const item = document.createElement("li");
item.textContent = "Новый пункт";

const list = document.querySelector(".list");
if (list) {
  list.append(item);
}
```

Для удаления используется remove(). Для атрибутов доступны getAttribute, setAttribute и removeAttribute.

## События

```js
if (button) {
  button.addEventListener("click", () => {
    console.log("Кнопка нажата");
  });
}
```

`getElementById` и `querySelector` могут вернуть `null`, поэтому перед регистрацией обработчика проверьте наличие элемента. Обработчик можно удалить, если сохранить ссылку на функцию:

```js
function handleClick() {
  console.log("click");
}

if (button) {
  button.addEventListener("click", handleClick);
  button.removeEventListener("click", handleClick);
}
```

## Объект события

```js
const form = document.querySelector("form");

if (form) {
  form.addEventListener("submit", (event) => {
    event.preventDefault();
    const data = new FormData(form);
    console.log(data.get("email"));
  });
}
```

preventDefault отменяет стандартное действие браузера. Используйте его только если действительно берёте действие под контроль.

## Всплытие и делегирование

Событие часто всплывает от целевого элемента к предкам. Поэтому обработчик можно разместить на общем контейнере:

```js
const list = document.querySelector(".list");

if (list) {
  list.addEventListener("click", (event) => {
    const target = event.target;

    if (!(target instanceof Element)) return;

    const button = target.closest("[data-action='remove']");
    if (!button || !list.contains(button)) return;

    button.closest(".list-item")?.remove();
  });
}
```

Делегирование удобно для динамически добавляемых элементов.

## Формы и валидация

Используйте семантические input, label, required и встроенные ограничения. Проверяйте данные и на клиенте, и на сервере: браузерная валидация не является защитой сервера.

## Практика

Сделайте список задач: добавление через форму, удаление по кнопке, переключение статуса через classList и делегирование событий. Добавьте пустое состояние и доступные подписи.

## Контрольные вопросы

* Что такое DOM?
* Чем querySelector отличается от querySelectorAll?
* Почему textContent безопаснее innerHTML для текста?
* Что делает preventDefault?
* Как работает всплытие?
* Для чего нужно делегирование событий?

## Чек-лист

* [ ] Нахожу элементы через DOM API.
* [ ] Безопасно изменяю текст и классы.
* [ ] Обрабатываю события через addEventListener.
* [ ] Понимаю bubbling и event delegation.
* [ ] Удаляю обработчики, когда они больше не нужны.
