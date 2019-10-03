## 单一数据源

整个应用的state被存储在一颗object tree中，并且这个object tree只存在一个store中

## state是只读的

唯一改变state的方法就是触发action

这样确保了视图和网络请求都不能直接修改state，相反它们只能够表达想要修改的意图，因为所有的修改都被集中化处理，且严格按照一个接一个的顺序执行，因此不用担心竞态条件的出现

## 使用纯函数来修改state

为了描述action如何改变state tree，你需要编写reducer