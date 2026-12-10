# Массивы и методы массивов

## Что такое массив

Массив — упорядоченная коллекция значений. Индексация начинается с нуля.

```js
const products = ["Кофе", "Чай", "Десерт"];
console.log(products[0]); // "Кофе"
console.log(products.length); // 3
```

## Изменение массива

```js
const items = ["A", "B"];
items.push("C");
items.pop();
items.unshift("X");
items.shift();
```

push/pop работают с концом, unshift/shift — с началом. Они изменяют исходный массив.

## Перебор

```js
const prices = [100, 200, 300];
prices.forEach((price, index) => {
  console.log(index, price);
});
```

forEach выполняет callback для каждого существующего элемента и не создаёт новый массив.

## map

Создаёт новый массив из результатов callback:

```js
const doubled = [1, 2, 3].map((value) => value * 2);
// [2, 4, 6]
```

## filter

Оставляет элементы, для которых callback вернул truthy:

```js
const available = products.filter((product) => product.inStock);
```

## find и includes

```js
const product = products.find((item) => item.id === 2);
const hasTea = ["Кофе", "Чай"].includes("Чай");
```

find возвращает первый найденный элемент или undefined. includes проверяет наличие значения.

## reduce

Сводит массив к одному результату:

```js
const total = [100, 200, 300].reduce(
  (sum, price) => sum + price,
  0
);
```

Начальное значение аккумулятора лучше указывать явно, особенно для потенциально пустого массива.

## Сортировка

```js
const numbers = [10, 2, 30];
const sorted = [...numbers].sort((a, b) => a - b);
```

sort изменяет массив. Для чисел передавайте comparator: без него значения сортируются как строки. Копия через spread сохраняет исходный массив.

## Неизменяющий подход

```js
const updated = items.map((item) =>
  item.id === targetId ? { ...item, active: true } : item
);
```

Такой подход создаёт новую коллекцию и удобен для UI-состояния. Но копирование через spread поверхностное.

## Цепочки методов

```js
const totalAvailable = products
  .filter((product) => product.inStock)
  .map((product) => product.price)
  .reduce((sum, price) => sum + price, 0);
```

Разбивайте сложные цепочки на промежуточные переменные, если это повышает читаемость.

## Практика

Дан массив объектов товаров. Получите список доступных товаров, массив их названий, найдите товар по id, отсортируйте цены и рассчитайте общую стоимость.

## Контрольные вопросы

* Чем map отличается от forEach?
* Что возвращает filter?
* Что вернёт find, если совпадения нет?
* Почему sort может изменить исходный массив?
* Для чего нужен начальный аккумулятор reduce?

## Чек-лист

* [ ] Создаю и изменяю массивы без мутаций там, где это оправдано.
* [ ] Различаю map, filter, find, some, every и reduce.
* [ ] Понимаю разницу между копирующими и мутирующими методами.
* [ ] Использую сортировку с корректным comparator.
* [ ] Умею связать методы массивов в читаемую цепочку.
