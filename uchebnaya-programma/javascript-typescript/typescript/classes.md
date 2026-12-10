---
description: >-
  Типизируем свойства и методы классов, implements, наследование, abstract и
  модификаторы доступа.
---

# Классы и объектно-ориентированная типизация

## 1. Класс и свойства

TypeScript расширяет синтаксис JavaScript классами с объявлениями типов:

```ts
class User {
  id: number
  name: string

  constructor(id: number, name: string) {
    this.id = id
    this.name = name
  }

  greet(): string {
    return 'Привет, ' + this.name
  }
}
```

Можно использовать сокращённую запись параметров конструктора через public, private, protected и readonly parameter properties.

```ts
class Product {
  constructor(
    public readonly id: number,
    public title: string,
    private price: number
  ) {}

  getPrice(): number {
    return this.price
  }
}
```

## 2. Модификаторы доступа

* public доступен везде и является поведением по умолчанию;
* private доступен внутри класса по правилам TypeScript;
* protected доступен внутри класса и его наследников;
* readonly запрещает переприсваивание после инициализации в допустимых местах.

Важно различать TypeScript private и JavaScript #private. private — ограничение системы типов; #field — реальное runtime-ограничение приватности JavaScript.

```ts
class Counter {
  #value = 0

  increment(): number {
    this.#value += 1
    return this.#value
  }
}
```

## 3. implements

Класс может реализовать контракт интерфейса:

```ts
interface Repository<T> {
  findById(id: string): Promise<T | undefined>
  save(item: T): Promise<void>
}

type User = { id: string; name: string }

class UserRepository implements Repository<User> {
  async findById(id: string): Promise<User | undefined> {
    return id === '1' ? { id, name: 'Анна' } : undefined
  }

  async save(item: User): Promise<void> {
    console.log(item)
  }
}
```

implements заставляет класс соответствовать форме интерфейса, но сам по себе не генерирует реализацию методов.

## 4. Наследование и protected

```ts
class BaseService {
  protected log(message: string): void {
    console.log(message)
  }
}

class ProductService extends BaseService {
  load(): void {
    this.log('Загрузка каталога')
  }
}
```

Наследование полезно, когда действительно существует отношение «является». Не используйте его только ради повторного использования нескольких строк. Композиция часто проще и гибче.

## 5. Абстрактные классы

```ts
abstract class PaymentProvider {
  abstract pay(amount: number): Promise<boolean>

  validateAmount(amount: number): void {
    if (amount <= 0) {
      throw new Error('Сумма должна быть положительной')
    }
  }
}

class DemoPaymentProvider extends PaymentProvider {
  async pay(amount: number): Promise<boolean> {
    this.validateAmount(amount)
    return true
  }
}
```

Нельзя напрямую создать экземпляр abstract-класса. Он задаёт общий контракт и может содержать готовую реализацию.

## 6. Статические поля и методы

static принадлежит самому классу, а не экземпляру:

```ts
class IdGenerator {
  private static current = 0

  static next(): number {
    this.current += 1
    return this.current
  }
}

const id = IdGenerator.next()
```

Используйте static для операций, не требующих состояния конкретного экземпляра.

## 7. Когда класс действительно нужен

Классы подходят для объектов с управляемым внутренним состоянием, инкапсуляцией и идентичностью экземпляра, а также для интеграции с API, ожидающим классы. Для DTO, конфигураций, объектов ответов API и большинства Vue-state моделей обычно достаточно обычных объектов и type/interface.

## Практика

1. Создайте класс Product с id, title и price.
2. Сделайте id readonly, а внутреннее поле приватным.
3. Опишите интерфейс Repository.
4. Реализуйте простой репозиторий в памяти.
5. Создайте abstract-сервис и конкретный наследник.
6. Сравните private и #private.

## Частые ошибки

* Применять классы к каждой модели данных.
* Путать private TypeScript с runtime-приватностью.
* Использовать protected для доступа из любой части приложения.
* Наследовать классы ради случайного переиспользования.
* Считать implements автоматической реализацией методов.

## Контрольные вопросы

1. Чем private отличается от #private?
2. Что проверяет implements?
3. Для чего нужен abstract?
4. Когда использовать static?
5. Когда объектный тип лучше класса?

## Чек-лист

* [ ] Типизирую поля, конструкторы и методы.
* [ ] Понимаю модификаторы доступа.
* [ ] Использую implements и abstract.
* [ ] Отличаю наследование от композиции.
* [ ] Выбираю класс только при наличии соответствующей модели поведения.
