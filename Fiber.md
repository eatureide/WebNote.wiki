React Fiber是一种基于浏览器的单线程调度算法：

React16之前，reconcilation 算法实际上是递归，想要中断递归是很困难的，React 16 开始使用了循环来替代之前的递归

Fiber： 一种将recocilation（递归diff），拆分成无数个小任务的算法；它随时能够停止，恢复，停止恢复的时机取决于当前的一帧（16ms）内，还没有足够的时间允许计算