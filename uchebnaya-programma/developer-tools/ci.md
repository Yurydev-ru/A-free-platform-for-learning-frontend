# CI на GitHub Actions

## Что такое CI

Continuous Integration (CI) — автоматическая проверка изменений при push или Pull Request. Pipeline может устанавливать зависимости, запускать lint, тесты, проверку типов и production build.

CI помогает обнаружить проблему до интеграции изменения в основную ветку.

## Workflow

GitHub Actions workflow хранится в `.github/workflows/*.yml`.

Пример базового pipeline для npm-проекта:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Setup Node
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run typecheck

      - name: Test
        run: npm run test -- --run

      - name: Build
        run: npm run build
```

В примере используются актуальные major-версии actions/checkout и actions/setup-node на момент редакции. Проверяйте release notes перед обновлением workflow: major-версии могут менять требования к runner и безопасности. Версия Node 22 указана как пример LTS-ветки; на дату проверки Node 22 и Node 24 имеют статус LTS. Выбирайте версию, совместимую с проектом и его зависимостями. Пример требует, чтобы указанные scripts реально существовали в package.json.

Официальные источники: [actions/checkout releases](https://github.com/actions/checkout/releases), [actions/setup-node releases](https://github.com/actions/setup-node/releases), [Node.js release schedule](https://nodejs.org/en/about/previous-releases).

## Секреты

Секреты задаются в настройках GitHub Actions или через защищённые environments. Не записывайте секреты в YAML, логи и исходный код. Выдавайте workflow только минимально необходимые permissions.

## Кэширование

Кэш зависимостей ускоряет установку, но не должен подменять lock-файл. Для npm используйте cache npm вместе с `npm ci`. При изменении lock-файла ключ кэша должен корректно обновляться.

## Проверки Pull Request

Часто pipeline запускается на pull\_request и публикует checks в PR. Branch protection может требовать успешного прохождения конкретных jobs перед merge.

## Практика

Добавьте workflow в учебный репозиторий. Запустите его через Pull Request, намеренно создайте lint-ошибку и убедитесь, что job завершилась неуспешно. Исправьте проблему и проверьте зелёный статус.

## Частые ошибки

* Workflow ссылается на отсутствующий npm script.
* Используется npm install вместо воспроизводимой npm ci без причины.
* Секреты выводятся в лог.
* CI не запускает typecheck или тесты.
* Branch protection не требует нужных checks.
* Кэш ошибочно считается гарантией корректности установки.

## Контрольные вопросы

1. Что такое CI?
2. Когда запускается workflow?
3. Для чего нужен npm ci?
4. Где хранить секреты?
5. Как branch protection использует checks?
6. Почему CI должен запускать те же базовые проверки, что и локальная разработка?

## Чек-лист

* [ ] Понимаю структуру workflow.
* [ ] Запускаю lint, typecheck, tests и build.
* [ ] Использую воспроизводимую установку зависимостей.
* [ ] Не раскрываю секреты в логах.
* [ ] Настраиваю обязательные checks для Pull Request.
