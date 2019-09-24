## EventLoop

* 首先执行同步代码，这属于宏任务
* 当执行完所有同步代码后，执行栈为空，查询是否有异步代码需要执行
* 执行所有微任务
* 当执行完所有微任务后，如有必要会渲染页面
* 然后开始下一轮EventLoop

## 微任务（microtask）
* promise
* MutationObserver

## 宏任务（macrotask）
* script
* setTimeout
* setInterval
* setImmediate
* I/O
* UI rending