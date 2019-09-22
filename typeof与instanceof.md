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

## 对象类型转原始类型
对象在转换类型的时候，会调用内置的[toPrimitive]函数，对于该函数来说，算法逻辑一般来说如下：
* 如果已经是原始类型了，就不需要转换了
* 如果需要转字符类型就调用x.toString(),转换为基础类型的话就返回转换的值，不是字符类型的话就先调用valueOf(), 如果转换为基础类型，就返回转换的值
* 如果没有返回原始类型，就会报错

当然也可以重写Symbol.toPrimitive，该方法在原始类型时调用优先级最高

```js
let a = {
  valueOf() {
    return 0
  },
  toString() {
    return '1'
  },
  [Symbol.toPrimitive]() {
    return 2
  }
}
1 + a // => 3
```