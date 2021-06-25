# Object destructing

🤢
```javascript
const array = [1, 4, 5, 8];
let a = array[0];
let b = array[1];
let c = array[2];
let d = array[3];
```

😊
```javascript
let [a, b, c, d] = array;
```

🤢
```javascript
const veryVeryVeryLongNamedObject = { sad: 😔, woow: 😮, kakaha: 💩 };

const fun = (veryVeryVeryLongNamedArgument) => {
  const decoratedGovno = `💎${veryVeryVeryLongNamedArgument.kakaha}💎`
  return { sad: veryVeryVeryLongNamedArgument.sad, woow: veryVeryVeryLongNamedArgument.woow, decoratedGovno };
}

fun(veryVeryVeryLongNamedObject)
```

😊
```javascript
const fun = ({ sad, woow, kakaha }) => {
  const decoratedGovno = `💎${kakaha}💎`
  return { sad, woow, decoratedGovno };
}

fun(veryVeryVeryLongNamedObject)
```

Удобно тем что легко брать только нужные ключи обьекта.

```javascript
const veryVeryVeryLongNamedObject = { sad: 😔, woow: 😮, kakaha: 💩 };

const { sad } = veryVeryVeryLongNamedObject;
```

Что отлично работает при экспорте/импорте:

```javascript
// file first.js
export { a, b, c };

// file second.js
import { b } from { 'first.js' }
```

