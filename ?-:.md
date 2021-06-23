Заменяет if во многих ситуациях

```javascript
let a = 10;
let b = 13;
let c = a < b ? "A" : "B";
console.log(c); // A
```

Может использоваться внутри выражений

```javascript
const checkIfMature = (a) => (a >= 18 ? "allowed" : "restricted");
console.log(checkIfMature(20)); // allowed
```

```javascript
let a = "Hello, my name is A.";
let b = "Hello, my name is B.";
let showA = true;
let showB = false;

console.log(`${showA ? a : ""} ${showB ? b : ""}`); // Hello, my name is A.
showB = true;
console.log(`${showA ? a : ""} ${showB ? b : ""}`); // Hello, my name is A. Hello, my name is B.
```