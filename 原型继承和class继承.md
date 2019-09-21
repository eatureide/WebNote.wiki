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
c.getValue() // 1
```