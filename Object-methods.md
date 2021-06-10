## Object.keys(obj)
Если нужны ключи объекта
```javascript
const obj = { a: 4, b: 13, c: 10 }
const keys = Object.keys(obj)
console.log(keys) // [a, b, c]
```
Что *обычно* равно
```javascript
const keys = [];
for (const key in obj) keys.push(key)
```

## Object.values(obj)
Если нужны значения всех ключей объекта
```javascript
const obj = { a: 4, b: 13, c: 10 }
const values = Object.values(obj)
console.log(values) // [4, 13, 10]
```
Что *обычно* равно
```javascript
const values = []
for (const key in obj) values.push(obj[key])
```
## Object.entries(obj)
Если нужно состряпать массив из массивов [ключ, значение] обьекта
```javascript
const obj = { a: 4, b: 13, c: 10 }
const entries = Object.entries(obj)
console.log(entries) // [['a', 4], ['b', 13 ], ['c', 10]]
```
Что *обычно* равно
```javascript
const entries = [];
for (const key in obj) entries.push([key, obj[key]])
```