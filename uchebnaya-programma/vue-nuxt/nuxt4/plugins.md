---
description: >-
  Создание Nuxt plugins, внедрение зависимостей, client/server plugins и
  useNuxtApp.
---

# Plugins и расширение Nuxt-приложения

## Цель урока

Понимать, когда нужен Nuxt plugin, как подключать библиотеки и как ограничивать plugin определённой средой выполнения.

## 1. Назначение plugins

Plugin позволяет выполнить код при инициализации Nuxt-приложения и при необходимости предоставить общие зависимости через Nuxt app context.

Файлы размещаются в **app/plugins** и автоматически обнаруживаются Nuxt:

```
app/plugins/
├── analytics.client.ts
└── formatters.ts
```

Не используйте plugin для каждой функции. Обычная чистая функция должна оставаться обычной утилитой.

## 2. Создание plugin

```ts
// app/plugins/formatters.ts
export default defineNuxtPlugin(() => {
  function formatPrice(value: number): string {
    return new Intl.NumberFormat('ru-RU', {
      style: 'currency',
      currency: 'EUR'
    }).format(value)
  }

  return {
    provide: {
      formatPrice
    }
  }
})
```

Nuxt предоставляет внедрённую зависимость через контекст приложения:

```ts
const { $formatPrice } = useNuxtApp()
const formatted = $formatPrice(120)
```

Для сложного приложения добавьте типовую декларацию для предоставляемого свойства, чтобы TypeScript знал его контракт. Например, создайте **app/types/nuxt.d.ts**:

```ts
declare module '#app' {
  interface NuxtApp {
    $formatPrice: (value: number) => string
  }
}

declare module 'vue' {
  interface ComponentCustomProperties {
    $formatPrice: (value: number) => string
  }
}

export {}
```

Не отключайте проверку типов ради обхода отсутствующей декларации.

## 3. Client и server plugins

Суффиксы ограничивают среду:

* **.client.ts** — только браузер;
* **.server.ts** — только сервер;
* без суффикса — plugin может выполняться в обеих средах.

Подключайте browser-only SDK через client plugin. Не импортируйте такие библиотеки в универсальный plugin, если они обращаются к window во время загрузки модуля.

## 4. Порядок и зависимости

Если один plugin зависит от другого, задавайте порядок явно согласно правилам Nuxt и имени файлов. Избегайте сложной цепочки взаимных зависимостей.

## 5. Plugin или composable?

| Сценарий                                 | Инструмент                     |
| ---------------------------------------- | ------------------------------ |
| Регистрация глобальной интеграции        | Plugin                         |
| Повторно используемая логика компонентов | Composable                     |
| Чистая функция форматирования            | Utility                        |
| Серверная инфраструктура                 | Server plugin / server utility |

## Практика

1. Создайте plugin форматирования цены.
2. Используйте его в компоненте.
3. Подключите browser-only библиотеку через client plugin.
4. Объясните, почему этот plugin нельзя выполнять на сервере.

## Частые ошибки

* Помещать всю бизнес-логику в plugins.
* Использовать window в универсальном plugin.
* Создавать глобальные зависимости без необходимости.
* Не типизировать свойства, добавленные через provide.
* Считать plugin заменой composable.

## Контрольные вопросы

1. Для чего нужен defineNuxtPlugin?
2. Что делает useNuxtApp?
3. Чем .client plugin отличается от универсального?
4. Когда лучше использовать composable?
5. Почему не следует создавать plugin для каждой утилиты?

## Чек-лист

* [ ] Понимаю назначение Nuxt plugins.
* [ ] Создаю plugin через defineNuxtPlugin.
* [ ] Использую provide и useNuxtApp.
* [ ] Учитываю server/client среду.
* [ ] Не перегружаю plugins бизнес-логикой.
