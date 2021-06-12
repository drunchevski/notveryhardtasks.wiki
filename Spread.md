# Spread 

## Array spreading

```javascript
const arr1 = [0, 3];
const arr2 = [4, 6];
const arr3 = [7, 8, 9];

const result = [..arr1, -3, ...arr3, ...arr2];
console.log(result) // [0, 3, -3, 7, 8, 9, 4, 6]
```

## Object spreading

```javascript
const obj1 = { a: 😁, b: 😄 };
const obj2 = { b: 😯, c: 😴 };

const result = { ...obj1, ...obj2, d: 🤗 };
console.log(result) // { a: 😁, b: 😯, c: 😴, d: 🤗 }
```

## Argument spreading

🤢
```javascript
const args = [5, -4, 8];
const fun = (a, b, c) => {
  console.log(a + b * 3 + c);
}
fun(args[0], args[1], args[2]) // 1
```

🙁
```javascript
const args = [5, -4, 8];
const fun = (...args) => {
  console.log(args[0] + args[1] * 3 + args[2]);
}
fun(args) // 1
```

😉
```javascript
const args = [5, -4, 8];
const fun = (a, b, c) => {
  console.log(a + b * 3 + c);
}
fun(...args) // 1
```

Самое большое применение - для функций с бесконечным количеством аргументов

```javascript
const arr = [1, 3, 4, 0, -4, 9];

console.log(Mathf.max(1, 3)); // 4
console.log(Mathf.max(1, 3, 4)); // 4
console.log(Mathf.max(...arr)); // 9
```

```javascript
const sum = (...nums) => nums.reduce((sum, n) => sum + n));

console.log(sum(1, 4, 5)); // 10
console.log(sum(1, 4)); // 5
```
Конечно же можно передавать и массив, но это не так удобно

```javascript
const sum = (nums) => nums.reduce((sum, n) => sum + n));

console.log(sum([1, 4, 5])); // 10
console.log(sum([1, 4])); // 5
```