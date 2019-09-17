>  promise的意思是承诺，表示未来将会完某个动作

```js
const PENDING = 'PENDING' //待定
const RESOLVED = 'RESOLVED' //完成
const REJECTED = 'REJECTED' //拒绝
```
> 首先创建三个常量表示该任务的状态，对于一些常用的值，都应该通过常量来管理，便于后期开发与维护

```js
function myPromise(fn) {
  const that = this
  that.state = PENDING
  that.value = null
  that.resolvedCallbacks = []
  that.rejectedCallbacks = []
}
```
代码分析：
-  初始状态（state）应该为 PENDING，初始的值（value）应该为空
-  resolvedCallbacks 与 rejectedCallbacks 均为空数组，用于保存成功或失败的动作

接下来继续完善该函数

```js
function resolve(value) {
    if (that.state === PENDING) {
        that.value = value
        that.state = RESOLVED
        that.resolvedCallbacks.map((fnc) => fnc(that.value))
    }
}

function reject(value) {
    if (that.state === PENDING) {
        that.value = value
        that.state = REJECTED
        that.rejectedCallbacks.map((fnc) => fnc(that.value))
    }
}
```
两个函数的意思基本一致，一起解释吧
- 当该函数的状态为PENDING时，更新state的值
- 该函数的任务状态更为 RESOLVED / REJECTED
- 遍历 resolvedCallbacks / rejectedCallbacks 并执行将要运行的动作

继续完善该函数
```js
try {
  fn(resolve, reject)
} catch (e) {
  reject(e)
}
```
- 很简单，执行传入的参数 **(注意myPromise传入的fn参数)** 并且将之前两个函数当做参数传进去
- 要注意的是，可能执行函数过程中会遇到错误，需要捕获错误并且执行 reject 函数

接下来我们可以写promise中的then了
```js
myPromise.prototype.then = function(onResolved, onRejected) {
    const that = this
    if(that.state === PENDING) {
        that.resolvedCallbacks.push(onResolved)
        that.rejectedCallbacks.push(onRejected)
    }
}
```
then函数的作用在于存储两个动作（成功或失败时），相当于存储then中的参数

> 好了，如果不算上空格，这个简易版的promise代码量不超过50行，如果有不理解的地方，可以尝试去输出传入的参数

完整版如下
```js
const PENDING = 'PENDING'
const RESOLVED = 'RESOLVED'
const REJECTED = 'REJECTED'

function myPromise(fn) {
    const that = this
    that.state = PENDING
    that.value = null
    that.resolvedCallbacks = []
    that.rejectedCallbacks = []

    function resolve(value) {
        if (that.state === PENDING) {
            that.value = value
            that.state = RESOLVED
            that.resolvedCallbacks.map((fnc) => fnc(that.value))
        }
    }

    function reject(value) {
        if (that.state === PENDING) {
            that.value = value
            that.state = REJECTED
            that.rejectedCallbacks.map((fnc) => fnc(that.value))
        }
    }

    try {
        fn(resolve, reject)
    } catch (err) {
        reject(err)
    }

}

myPromise.prototype.then = function(onResolved, onRejected) {
    const that = this
    if(that.state === PENDING) {
        that.resolvedCallbacks.push(onResolved)
        that.rejectedCallbacks.push(onRejected)
    }
}


new myPromise((resolve, reject) => {
    setTimeout(() => {
        resolve(1)
    }, 1000)
}).then((value) => {
    console.log(value)
})
```
> 可以直接CV到浏览器运行，代码拆开来一点点分析的话，真的很简单