javascript内存管理对于我们来说是自动的，不可见的。当我们创建原始类型，对象，函数等待，都会占用内存。

当这些数据不被需要后会发生什么？javascript引擎如何发现并清除它们？

## 可触及（Reachability）

javascript内存管理的关键概念是可触及（reachability）

简单来说，“可触及”，的值就是可访问的，可用的，他们被安全存储在内存。

1、以下是一些必定“可触及”的值，不管出于任何原因，都不能删除：
* 当前函数的局部变量和参数
* 当前调用链中所有函数的局部变量和参数
* 全局变量
* 以及其它内部变量

这些值都称为root

1、其他值是否可触及视乎它是否被root及其它引用链引用
* 假设有一个对象存在于局部变量，它的值引用了另一个对象，如果这个对象是可触及的，则它引用的对象也是可触及的。

javascript引擎有一个垃圾回收后台进程，监控着所有对象，当对象不可触及时将其删除

```js
let user = {
  name: 'john
}
```

![](https://segmentfault.com/img/remote/1460000015641171?w=120&h=133)

箭头代表的是对象引用。全局变量user引用了对象{name:'john'}（简称此对象为john），john的name属性存储的是一个原始值，所以无其它引用。

如果覆盖user，对john的引用就丢失了：

```js
user = null
```

![](https://segmentfault.com/img/remote/1460000015641172?w=194&h=153)

现在john变得不可触及，垃圾回收机制会将其删除并释放内存。

## 两个引用

如果我们从user复制到admin：
```js
let user = {
  name: 'john
}

let admin = user
```
![](https://segmentfault.com/img/remote/1460000015641173?w=122&h=127)

如果重复一次这个操作：
```js
user = null
```

...这个对象依然是可以通过admin访问，所以它依然存在于内存。如果我们把admin也覆盖为null，它就会被删除了。

## 互相引用的对象

这个例子比较复杂

```js
function marry(man, woman) {
  woman.husband = man
  man.wife = woman

  return {
    father: man,
    mother: woman
  }
}

let family = marry({
  name: 'john'
}, {
  name: 'ann'
})
```

marry函数让两个参数对象互相引用，返回一个包含两者的新对象，结构如下：

![](https://segmentfault.com/img/remote/1460000015641174?w=329&h=185)

暂时所有对象都是可触及的，但我们现在决定移除这两个引用：
```js
delete family.father
delete family.mother.husband
```

只删除一个对象引用不会有什么影响，但是两个引用同时删除，我们可以看到john已经不被任何对象引用了：

![](https://segmentfault.com/img/remote/1460000015641176?w=390&h=205)

即使john还在引用别人，但它不被别人引用，所以john现在已经不可触及，将会被移除

垃圾回收后：

![](https://segmentfault.com/img/remote/1460000015641177?w=120&h=200)

## 孤岛（unreachable island）

也有可能有一大堆互相引用的对象整块（像个孤岛）都不可触及了

对上面的对象进行操作：

```js
family = null
```

![](https://segmentfault.com/img/remote/1460000015641178?w=405&h=239)

这个例子展示了“可触及”这个概念的重要性

尽管john和ann互相依赖，但这仍不足够

family对象整个已经切断了与root的连接，没有任何东西引用到这里，所以整个孤岛遥不可及，只能等待被清除

## 内部算法

基础的垃圾回收算法被称为“标记-清除算法（mark-and-sweep）”

* 垃圾回收器获取并标记root
* 然后访问并标记来自他们的所有引用
* 访问被标记的对象，标记他们的引用。所有被访问过的对象都会被记录，以后将不会重复访问同一对象
* ...直到只剩下未访问的引用
* 所有未标记的对象都会被移除

举个例子，假设对象结构如下：

![](https://segmentfault.com/img/remote/1460000015641179?w=373&h=189)

很明显，右侧有一个孤岛，现在使用“标记-清除”的方法处理它

首先，标记root：

![](https://segmentfault.com/img/remote/1460000015641180?w=373&h=189)

然后标记他们的引用

![](https://segmentfault.com/img/remote/1460000015641181?w=373&h=189)

...标记他们的引用的引用

![](https://segmentfault.com/img/remote/1460000015641182?w=373&h=189)

现在没有访问过的对象会被认为是不可触及，他们将会被删除：

![](https://segmentfault.com/img/remote/1460000015641183?w=379&h=192)

这就是垃圾回收的工作原理

javascript引擎在不影响执行的情况下做了很多优化，使这个过程的垃圾回收率更高：

* 分代式收集 -- 对象会被分为“新生代”和“老生代”。很多对象完成任务后很快就不再需要了，所以他们的清理可以很频繁，而在清理中留下的称为“老生代”一员。
* 增量收集 -- 如果对象很多，很难一次标记所有对象，这个过程甚至对程序产生了明显的延迟，所以引擎会尝试把这个操作分割成多份，每次执行一份，这样做要记录额外的数据，但是可以有效降低延迟对用户体验的影响。
* 闲时收集 -- 垃圾回收器尽量只在cpu空闲时运行，减少对程序执行的影响。

`引用：https://segmentfault.com/a/1190000015641168?tdsourcetag=s_pctim_aiomsg，所有文章均手动敲出，以加强记忆`
