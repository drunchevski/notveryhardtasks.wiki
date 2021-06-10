# for of

Обход массива:

```javascript
const array = [4, 3, 5, 10];
for (const el of array) {
  console.log(el); // 4 3 5 10
}
```

**На обычном объекте использовать `for of` нельзя**


# for in

Обход объекта

```javascript
const obj = { a: 4, b: 3, c: 5, d: 10 };
for (const el in obj) {
  console.log(el); // a b c d
  console.log(obj[el]); // 4 3 5 10
}
```

`for in` можно использовать и на массивах (индекс равен ключу в плане обращения), те
```javascript
const array = [4, 5, 7, 0];
for (const idx in array) {
  console.log(idx); // 0 1 2 3
  console.log(array[idx]); // 4 5 7 0
}
```

# Ещё пример

```javascript
const keyarray = ['a', 'c'];
const obj = { a: [4, 6], b: [6, 7], c: [0, 10] };
for (const key of keyarray) {
  console.log(key) // a c
  for (const num of obj[key]) {
    console.log(num) // 4 6 0 10  
  }
}
```
**реальный** вывод консоли будет следующим 
```
a
4
6
c
0
10
```


В комментариях не будет учитываться порядок выведенных значений




