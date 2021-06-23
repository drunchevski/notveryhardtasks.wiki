## && - Логический И (AND)

### A && B

| A \ B | false | true |
| --- | --- | --- |
| false | false | false |
| true | false | true |

`if ((10 < 15) && (12 > 10)) console.log("wow") // wow`

Важно что следующие условие в цепочке проверяется **только** если предыдущее оказалось истинным. 

```javascript
const checkAndLog = a => {
   console.log(a);
   return (a < 0);
}

const superCheck = (checkAndLog(-5) && // -5 *(в выражение придет true)*
    checkAndLog(-4) && // -4 *(в выражение придет true)*
    checkAndLog(-1) && // -1 *(в выражение придет true)*
    checkAndLog(13) && // 13 *(в выражение придет false)*
    checkAndLog(-5)) // - не выполнится так как предыдущее условие уже ложно

console.log(superCheck) // false
```

Подобное поведение **ОЧЕНЬ** важно так как позволяет сделать следующую запись

```javascript
const logA = (obj) => (obj.a && console.log(obj.a))

let testObj1 = { A: 10 }
let testObj2 = { B: 13 }

logA(testObj1) // 10
logA(testObj2) // ничего, так как до вызова console.log мы не добрались
```

## || - Логический ИЛИ (OR)

### A || B

| A \ B | false | true |
| --- | --- | --- |
| false | false | true |
| true | true | true |

`if ((10 < 15) && (8 > 10)) console.log("wow") // wow`

Цепочка проходится всегда

Важно что || возвращает значение, а не true/false
Это позволяет писать следующее

```javascript
let a = null
let b = 30
let c = a || b
console.log(c) // 30

let d = 0
let g = undefined
let j = false
c = a | b | d | g | j | b
console.log(c) // 30
```

Полный список значений, которые считаются истинными или ложными легко загуглить😁

## ?? - Nullish coalescing operator

`||` отлично работает для установки дефолтных значений переменным или обьектам, кроме одной ситуации:
что если 0 считается валидным значением? Например температура или кол-во чего-либо? Как отличить отсуствие аргумента от нуля?

На помощь приходит `??`:

```
null || 10 -> 10
0 || 10 -> 10
```

Исправляется в
```
null ?? 10 -> 10
0 ?? 10 -> 0
```