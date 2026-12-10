# Node.js и окружение проекта

## Что такое Node.js

Node.js — среда выполнения JavaScript вне браузера, построенная на движке V8. Она позволяет запускать инструменты сборки, тестирования, серверный JavaScript и CLI-программы.

Node.js не является браузером: в нём нет DOM и window по умолчанию. При этом доступны серверные API, файловая система и сетевые модули.

## Проверка окружения

```bash
node --version
npm --version
node -e "console.log(process.version)"
```

Версия Node должна соответствовать требованиям проекта и CI. Проверяйте `engines` в package.json, `.nvmrc` или аналогичный файл версии, если он используется командой. Для production выбирайте поддерживаемую LTS-ветку; на дату редакции Node 22 и Node 24 имеют статус LTS. Это не означает, что любой проект автоматически совместим с обеими версиями — учитывайте требования Nuxt, Vite и зависимостей. Актуальный статус: [Node.js release schedule](https://nodejs.org/en/about/previous-releases).

## package.json

```json
{
  "name": "frontend-lab",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vue-tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint ."
  }
}
```

* `scripts` описывает команды проекта.
* `dependencies` содержит пакеты, необходимые приложению во время работы.
* `devDependencies` содержит инструменты разработки и сборки.
* `type: module` включает ESM-семантику для файлов Node.js в рамках пакета.

В Nuxt часть scripts и зависимостей отличается. Не переносите пример Vite в Nuxt без адаптации к package.json конкретного проекта.

## Переменные окружения

Переменные окружения позволяют передавать настройки процессу без жёсткого встраивания в код.

Файл `.env` часто используется локально, но должен быть исключён из Git, если содержит секреты.

```
API_BASE_URL=https://api.example.test
INTERNAL_API_TOKEN=local-secret
```

В Nuxt публичные переменные задаются через `runtimeConfig.public`, приватные — через серверную часть runtimeConfig. Не помещайте секреты в public config: эти значения доступны клиенту.

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    internalApiToken: "",
    public: {
      apiBase: ""
    }
  }
});
```

Значения могут переопределяться соответствующими переменными окружения на сервере. Секреты должны оставаться только на сервере.

## .gitignore и шаблоны env

В репозиторий обычно добавляют `.env.example` с именами переменных и безопасными примерами без настоящих токенов. Сам `.env` исключают.

```gitignore
node_modules/
.nuxt/
.output/
.env
.env.*
!.env.example
dist/
```

Список исключений должен учитывать реальные артефакты и правила команды.

## Практика

1. Проверьте версию Node.js.
2. Изучите scripts и dependencies в package.json.
3. Добавьте `.env.example` с API\_BASE\_URL.
4. Убедитесь, что локальный `.env` игнорируется Git.
5. В Nuxt проверьте, что приватное значение не попадает в public config и HTML.

## Частые ошибки

* Использование неподдерживаемой версии Node.
* Секрет в `runtimeConfig.public`.
* Коммит файла .env.
* Путаница между браузерным и Node.js API.
* Запуск scripts не из корня проекта.

## Контрольные вопросы

1. Что такое runtime?
2. Чем Node.js отличается от браузера?
3. Для чего нужен package.json?
4. Чем dependencies отличаются от devDependencies?
5. Почему секрет нельзя помещать в runtimeConfig.public?
6. Для чего нужен .env.example?

## Чек-лист

* [ ] Проверяю версию Node и требования проекта.
* [ ] Понимаю назначение package.json.
* [ ] Различаю dependencies и devDependencies.
* [ ] Исключаю локальные env-файлы из Git.
* [ ] Размещаю секреты только в серверной конфигурации.
