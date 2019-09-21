在js中并不存在类，class只是语法糖，本质还是函数
```js
class person {}
person instanceof Function // true
```
## 组合继承
组合继承是最常用的继承方式：

```js
function parent(value) {
  this.val = value
}

parent.prototype.getValue = function () {
  console.log(this.val)
}

function child(value) {
  parent.call(this, value)
}

child.prototype = new parent()

const c = new child(1)
c.getValue()
console.log(c instanceof parent) // true
```
以上继承方式的核心是在字类的构造函数中通过parent.call(this)继承父类的属性，然后改变字类的原型为 new Parent()来继承父类函数。

这种继承方式优点在于构造函数可以传参，不会与父类引用属性共享，可以复用父类的函数，但是也存在一个缺点就是继承父类函数的时候调用了父类构造函数，导致子类的原型上多了不需要的属性，造成内存上的浪费。