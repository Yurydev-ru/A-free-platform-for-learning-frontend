# Fetch API и работа с сервером

## HTTP и API

Клиент отправляет HTTP-запрос серверу и получает ответ. API задаёт правила взаимодействия: адреса ресурсов, методы, заголовки, формат данных и коды состояния.

Основные методы:

* GET — получить ресурс;
* POST — отправить данные или создать ресурс;
* PUT — заменить ресурс;
* PATCH — частично обновить ресурс;
* DELETE — удалить ресурс.

## Простой запрос

```js
async function loadUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}
```

Fetch отклоняет Promise при сетевой ошибке, но HTTP 404 или 500 сами по себе не приводят к reject. Проверяйте response.ok.

## Отправка JSON

```js
async function createUser(user) {
  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(user),
  });

  if (!response.ok) {
    throw new Error(`Не удалось создать пользователя: ${response.status}`);
  }

  return response.json();
}
```

Заголовок Content-Type сообщает серверу формат тела запроса. Сервер должен проверить, валидировать и безопасно обработать входные данные.

## Обработка состояния интерфейса

При загрузке данных обычно нужны состояния:

* loading — запрос выполняется;
* success — данные получены;
* empty — данных нет;
* error — произошла ошибка.

Не показывайте пользователю бесконечный индикатор при неудачном запросе. Предусмотрите повторную попытку и понятное сообщение.

## Отмена запроса

```js
const controller = new AbortController();
const cancelButton = document.querySelector("#cancel-request");

cancelButton?.addEventListener("click", () => {
  controller.abort();
});

try {
  const response = await fetch("/api/products", {
    signal: controller.signal,
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const products = await response.json();
  console.log(products);
} catch (error) {
  if (error instanceof DOMException && error.name === "AbortError") {
    console.log("Запрос отменён");
  } else {
    throw error;
  }
}
```

В этом примере кнопка отмены вызывает `abort()`, пока запрос выполняется. В компоненте Vue или React обычно отмену связывают с очисткой эффекта или размонтированием компонента. После завершения запроса отменять уже нечего.

## CORS и безопасность

CORS — механизм браузера, ограничивающий чтение ответов между разными origin. Сервер должен явно разрешить нужный origin и методы. Не отключайте безопасность браузера ради обхода CORS.

Не храните секретные API-ключи в frontend-коде: собранный JavaScript доступен пользователю. Авторизацию и секреты обрабатывайте на серверной стороне. Не доверяйте данным клиента.

## Практика

Используйте открытый тестовый API или локальный mock-сервер. Получите список записей, отобразите loading/error/success, отправьте POST-запрос, обработайте неуспешный статус и отмените устаревший запрос.

## Контрольные вопросы

1. Чем GET отличается от POST?
2. Почему нужно проверять response.ok?
3. Для чего нужен JSON.stringify?
4. Что такое CORS?
5. Как отменить fetch?
6. Почему нельзя хранить секретный ключ в клиентском коде?

## Чек-лист

* [ ] Выполняю запрос через fetch.
* [ ] Проверяю response.ok.
* [ ] Обрабатываю сетевые и HTTP-ошибки.
* [ ] Учитываю JSON и другие форматы ответа.
* [ ] Использую AbortController для отмены запроса.
