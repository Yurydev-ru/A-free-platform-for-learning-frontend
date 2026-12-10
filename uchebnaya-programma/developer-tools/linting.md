# ESLint и Stylelint: статический анализ кода

## Что такое lint

Linter анализирует исходный код и сообщает о потенциальных ошибках, нарушениях соглашений и подозрительных конструкциях. Он не доказывает, что приложение работает правильно, и не заменяет тесты.

ESLint анализирует JavaScript и TypeScript через соответствующие парсеры и плагины. Stylelint предназначен для CSS/SCSS.

## ESLint 9+ и flat config

Начиная с ESLint 9 flat config является форматом конфигурации по умолчанию. В актуальном ESLint 10 он продолжает использоваться. Конфигурация обычно находится в `eslint.config.js`, `eslint.config.mjs` или `eslint.config.cjs`. Для нового проекта выбирайте актуальную совместимую версию ESLint и проверяйте поддержку используемых parser и plugins.

Минимальный иллюстративный пример:

```js
import js from "@eslint/js";
import tsParser from "@typescript-eslint/parser";
import tsPlugin from "@typescript-eslint/eslint-plugin";

export default [
  js.configs.recommended,
  {
    files: ["**/*.ts", "**/*.tsx"],
    languageOptions: {
      parser: tsParser
    },
    plugins: {
      "@typescript-eslint": tsPlugin
    },
    rules: {
      "@typescript-eslint/no-unused-vars": "error"
    }
  }
];
```

Это демонстрация формы flat config, а не готовая конфигурация для Nuxt/Vue. Пример показывает прямое подключение parser/plugin; в реальном проекте предпочтительнее совместимые рекомендованные конфигурации typescript-eslint и eslint-plugin-vue, чтобы не пропустить настройки файлов .vue. Для Vue SFC нужны Vue parser/plugin и согласованная интеграция TypeScript. Используйте совместимые версии пакетов и официальный preset соответствующего стека.

Официальная документация: [ESLint configuration files](https://eslint.org/docs/latest/use/configure/configuration-files) и [migration guide](https://eslint.org/docs/latest/use/configure/migration-guide).

## Правила и уровни

* `off` — правило отключено.
* `warn` — предупреждение.
* `error` — ошибка, часто блокирующая CI.

Не превращайте конфигурацию в список сотен правил без понимания. Начните с рекомендуемого набора и добавляйте правила по мере появления реальных проблем.

## @stylistic

Плагин @stylistic предоставляет правила форматирования и стилистики. Выберите единый источник форматирования. Не заставляйте ESLint и отдельный formatter конкурировать за одни и те же правила.

## Stylelint и SCSS

Stylelint анализирует CSS и SCSS. Для SCSS подключается соответствующий синтаксис и правила. Следите, чтобы конфигурация соответствовала используемым возможностям CSS и Sass.

## Запуск

```bash
npm run lint
npx eslint app
npx stylelint "app/**/*.{css,scss}"
```

Скрипты и glob-пути должны соответствовать реальной структуре репозитория.

## Автоисправление

```bash
npx eslint app --fix
```

Автоисправление может изменить файлы. Перед запуском сохраните работу и после проверьте diff. Не используйте --fix как способ скрыть непонятные ошибки.

## Практика

Добавьте ESLint в небольшой TypeScript-проект, включите правило no-unused-vars, намеренно создайте неиспользуемую переменную и проверьте вывод. Затем настройте Stylelint для одного SCSS-файла и исправьте одно предупреждение.

## Частые ошибки

* Смешение legacy .eslintrc и flat config без миграции.
* Несовместимые версии parser/plugin.
* ESLint и formatter спорят за стиль.
* Игнорирование предупреждений.
* Запуск lint только локально, но не в CI.
* Слишком широкие ignore patterns скрывают важные файлы.

## Контрольные вопросы

1. Чем lint отличается от тестирования?
2. Почему ESLint 9 использует flat config?
3. Для чего нужен parser?
4. Что делает уровень error?
5. Почему не следует включать автоисправление без просмотра diff?
6. Для чего нужен Stylelint в SCSS-проекте?

## Чек-лист

* [ ] Понимаю назначение ESLint и Stylelint.
* [ ] Использую конфигурацию, совместимую с версиями пакетов.
* [ ] Разделяю lint и форматирование.
* [ ] Проверяю изменения после --fix.
* [ ] Запускаю lint локально и в CI.
