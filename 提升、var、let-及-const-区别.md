提升（hoisting）的概念
```js
console.log(a) // undefined
var a = 1
```
虽然变量未被声明，但却可以使用这个变量，这种情况就叫做声明，并且提升的是声明（var）

```js
// 实际上，代码是这样的
var a
console.log(a) // undefined
a = 1
```

```js
var a = 10
var a
console.log(a)
```
对于这个例子，如果你认为打印的值是undefined那就大错特错了，正确结果应该是10，这段代码应该这么看

```js
var a
var a 
a = 10
console.log(a)
```

需要注意的是，函数也有提升的特性，且优于变量提升

```js
console.log(a) //f a() {}
function a(){}
var a = 1
```

总结下：使用var声明的变量会被提升到作用域的顶部

```js
var a = 1
let b = 1
const c = 1
console.log(window.b) // undefined
console.log(window. c) // undefined

function test(){
  console.log(a)
  let a
}
test()
```

* 全局作用下使用let和const声明变量，变量并不会挂载到window上（scope中的script内），这就和var声明有了区别
* 在test函数中寻找a，会优先从函数里寻找，由于let是没有变量提升的，所以会报错。

那么，为什么有变量提升这个特性呢？其实提升存在的根本原因是为了解决函数互相调用的情况
```js
function test1() {
    test2()
}
function test2() {
    test1()
}
test1()
```
假如不存在提升这个情况，那么就实现不了上述的代码，因为不可能存在 test1 在 test2 前面然后 test2 又在 test1 前面。