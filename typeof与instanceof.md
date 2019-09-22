## typeof

typeof对于原始类型来说，除了null都可以正确显示类型
```js
type of 1 // number
type of '1' // string
type of undefined // undefined
type of true // boolean
type of symbol // symbol
```
typeof对于对象来说，除了函数都会显示object，所以说typeof并不能准确判断变量到底是什么类型
```js
type of [] // object
type of {} // object
type of console.log //function
```

如果想判断一个对象的正确类型，这时候可以使用instanceof，因为内部机制是通过原型链判断的

```js
const person = function() {}
const p1 = new Person()
p1 instnaceof person // true

var str = 'hello world'
str instanceof string // false

var str1 = new String('hello world')
str1 instanceof string
```