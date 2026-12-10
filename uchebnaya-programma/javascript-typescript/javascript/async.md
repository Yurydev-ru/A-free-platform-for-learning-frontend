# Асинхронный JavaScript

## Синхронный и асинхронный код

Синхронные операции выполняются последовательно. Асинхронные позволяют начать операцию, результат которой будет доступен позже, не блокируя основной поток ожиданием сети или таймера.

JavaScript в браузере выполняет код в основном потоке, а среда предоставляет Web API и механизм очередей задач. Event loop координирует выполнение стека и очередей.

## Таймеры

```js
console.log("Первый");

setTimeout(() => {
  console.log("После задержки");
}, 0);

console.log("Второй");
```

Сначала выполняется текущий синхронный код, затем callback таймера попадёт в очередь задач. Задержка setTimeout — минимальный порог, а не точное время запуска.

## Callback

Функция обратного вызова передаётся другой функции для выполнения позже:

```js
function loadData(callback) {
  setTimeout(() => callback(null, ["A", "B"]), 100);
}
```

Глубокая вложенность callback усложняет обработку ошибок и чтение. Promise помогает структурировать асинхронный код.

## Promise

Promise представляет будущее завершение операции. Состояния: pending, fulfilled и rejected.

```js
const promise = new Promise((resolve, reject) => {
  const success = true;
  if (success) resolve("Готово");
  else reject(new Error("Не удалось"));
});

promise
  .then((value) => console.log(value))
  .catch((error) => console.error(error))
  .finally(() => console.log("Завершено"));
```

then обрабатывает успешное значение и возвращает новый Promise. catch обрабатывает отклонение. finally выполняется независимо от результата.

## async / await

```js
async function getMessage() {
  try {
    const result = await Promise.resolve("Привет");
    return result;
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

async-функция всегда возвращает Promise. await приостанавливает выполнение этой async-функции до завершения Promise, но не блокирует весь поток JavaScript.

## Параллельное выполнение

```js
const [users, products] = await Promise.all([
  getUsers(),
  getProducts(),
]);
```

Promise.all ждёт все операции и отклоняется при первой ошибке. Другие варианты:

* Promise.allSettled — дождаться всех результатов независимо от ошибок.
* Promise.race — результат первого завершившегося Promise.
* Promise.any — первый успешно выполненный Promise.

## Обработка ошибок

Используйте try/catch вокруг await, обрабатывайте ошибки на подходящем уровне и не скрывайте их пустым catch. Для отмены поддерживаемых операций применяйте AbortController.

## Практика

Создайте Promise с задержкой, перепишите цепочку then на async/await, запустите два независимых запроса параллельно через Promise.all и обработайте ошибку.

## Контрольные вопросы

1. Что такое Promise?
2. Какие у него состояния?
3. Почему setTimeout(..., 0) не запускается немедленно?
4. Что возвращает async-функция?
5. Чем Promise.all отличается от allSettled?
6. Блокирует ли await весь JavaScript-поток?

## Чек-лист

* [ ] Объясняю состояния Promise.
* [ ] Использую async/await и обрабатываю ошибки.
* [ ] Различаю microtasks и tasks на базовом уровне.
* [ ] Выбираю Promise.all или allSettled по требованиям.
* [ ] Не блокирую интерфейс тяжёлой синхронной работой.
