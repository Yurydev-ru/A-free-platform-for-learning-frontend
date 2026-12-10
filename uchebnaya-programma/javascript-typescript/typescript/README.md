---
description: >-
  Практический маршрут по TypeScript: от настройки strict-проекта до Vue 3, Nuxt
  4 и архитектуры приложения.
expanded: true
---

# TypeScript — типизированный JavaScript

TypeScript расширяет JavaScript системой статических типов. Он помогает обнаруживать часть ошибок до запуска программы, делает контракты функций и компонентов явными и улучшает автодополнение в редакторе. При этом TypeScript не заменяет JavaScript: браузер и Node.js исполняют JavaScript, а типы TypeScript удаляются при компиляции или обработке сборщиком.

## Что вы изучите

Модуль рассчитан на разработчика, который уже знаком с основами JavaScript: переменными, функциями, массивами, объектами, модулями, DOM и асинхронным кодом.

| Этап                  | Результат                                                    |
| --------------------- | ------------------------------------------------------------ |
| Основы и настройка    | Создаёте проект с корректной конфигурацией компилятора       |
| Типы и inference      | Умеете описывать данные без избыточных аннотаций             |
| Объекты и объединения | Строите точные модели данных и безопасно сужаете типы        |
| Функции и generics    | Пишете переиспользуемые типобезопасные API                   |
| Продвинутые типы      | Используете utility, mapped и conditional types осознанно    |
| Браузер и сеть        | Безопасно работаете с DOM и недоверенными ответами API       |
| Vue 3 и Nuxt 4        | Типизируете props, события, composables и серверные маршруты |
| Итоговый проект       | Собираете небольшой каталог с типами на всех слоях           |

## Рекомендуемый порядок

1. [Введение в TypeScript и настройка проекта](./introduction "relative-link")
2. [Примитивы, inference и базовые типы](./primitives-inference "relative-link")
3. [Массивы, кортежи и перечисления](./arrays-tuples-enums "relative-link")
4. [Объекты, type и interface](./objects-type-interface "relative-link")
5. [Union, intersection и narrowing](./unions-narrowing "relative-link")
6. [Функции и generics](./functions-generics "relative-link")
7. [Utility, mapped и conditional types](./advanced-types "relative-link")
8. [Классы и объектно-ориентированная типизация](./classes "relative-link")
9. [DOM, события и Fetch API](./dom-fetch-api "relative-link")
10. [TypeScript с Vue 3](./vue "relative-link")
11. [TypeScript с Nuxt 4](./nuxt "relative-link")
12. [Практика: типобезопасный каталог](./practice "relative-link")

## Основная идея

Сначала описывайте реальные данные и поведение программы, а уже затем выбирайте для них типы. Не пытайтесь сделать типовую систему максимально сложной. Хороший тип помогает понять код и не допускает некорректные состояния; плохой тип скрывает ошибки за приведениями и сложными конструкциями.

## Инструменты

* TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/
* Playground: https://www.typescriptlang.org/play
* Vue — TypeScript с Composition API: https://vuejs.org/guide/typescript/composition-api
* Nuxt 4 — документация: https://nuxt.com/docs/4.x

## Критерии завершения

После модуля вы должны уметь включить strict-проверки, моделировать API-ответы, работать с union и generics, отличать статическую проверку от runtime-валидации и поддерживать типы в Vue/Nuxt-проекте.
