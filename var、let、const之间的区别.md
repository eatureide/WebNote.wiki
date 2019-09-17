```js
console.log(a) // undefined
var a = 1
```
虽然变量没有被声明，但是可以使用这个未被声明的变量，这种情况就叫做提升，提升的是声明

代码实际会变成这样子
```js
var a
console.log(a) // undefined
a = 1
```
再来一个
```js
var a = 10
var a
console.log(a)
```
对于上面这个例子，如果认为是undefine就错了，答案应该是10，我们应该这样来看代码
```js
var a
var a
a = 10
console.log(a)
```
不仅var声明的变量会发生提升的情况，函数也会被提升，并且优于变量提升。
```js
console.log(a) // ƒ a() {}
function a() {}
var a = 1
```