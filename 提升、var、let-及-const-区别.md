> 提升（hoisting）的概念
```js
console.log(a) // undefined
var a = 1
```
> 虽然变量未被声明，但却可以使用这个变量，这种情况就叫做生命，并且提升的是声明（var）

```js
// 实际上，代码是这样的
var a
console.log(a) // undefined
a = 1
```

> 再看一个例子
```js
var a = 10
var a
console.log(a)
```
> 对于这个例子，如果你认为打印的值是undefined那就大错特错了，正确结果应该是10，这段代码应该这么看

```js
var a
var a 
a = 10
console.log(a)
```

> 需要注意的是，函数也有提升的特性，且优于变量提升
```js
console.log(a) //f a() {}
function a(){}
var a = 1
```

> 总结下：使用var声明的变量会被提升到作用域的顶部