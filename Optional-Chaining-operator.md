Допустим нам пришел обьект и если в нём есть нужный нам ключ/метод нам нужно его получить/вызвать.

Ожидается что в обьекте может быть ключ `b` у которого есть ключ `c`, мы хотим получить его в переменную `d`;

`const testObj = { a: 13, c: 14, fun: (value) => value * value }`

Попытка написать просто `obj.b.c` приведет к ошибке, которая скажет что `c` нельзя получить у `b` тк `b` не определен в обьекте `obj`, а следовательно равен `undefined`, а брать поля у него `undefined.c` нельзя. При этом наличие `c` в `b` (если он будет не важно) - если `b` есть, а `c` в нём нет он будет равен `undefined` без ошибки.

Попытка вызвать `testObj.fun()` у обьекта без фукнции `fun` также вызовет ошибку

### 😣

```javascript
let d;
if (testObj.b) {
   d = testObj.b.c;
}

if (testObj.fun) {
   console.log(testObj.fun(4)) // 16
}
```

### 😕

```javascript
let d = (testObj.b && testObj.b.c)

testObj.fun && console.log(testObj.fun(4)); // 16
```

### 😁

```javascript
let d = testObj.b?.c
console.log(estObj?.fun(4)) // 16
```