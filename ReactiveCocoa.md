# 简介 
（后文均简称RAC）具有函数式编程和响应式编程的特性，是iOS平台对FRP编程思想的实现。
RAC的核心是信号（由R
ACSignal表示），信号是数据流，可以被绑定和传递，通过对信号进行链接，组合和响应，以声明方式编写代码，而不需要持续观察和更新变量。

# 思想
函数式编程（Functional Programming）：使用高阶函数，例如函数用其他函数作为参数。
响应式编程（Reactive Programming）：关注于数据流和变化传播。
把异步的代码以同步的方式写出来。a=b+c

# 解决什么问题
 
UI数据绑定
UI控件通常需要绑定一个事件，RAC可以很方便的绑定任何数据流到控件上。

用户交互事件绑定
RAC为可交互的UI控件提供了一系列能发送Signal信号的方法。这些数据流会在用户交互中相互传递。

解决状态以及状态之间依赖过多的问题
有了RAC的绑定之后，可以不用在关心各种复杂的状态，isSelect，isFinish……也解决了这些状态在后期很难维护的问题。

消息传递机制的大统一
OC中编程原来消息传递机制有以下几种：Delegate，Block Callback，Target-Action，Notification，KVO.

RAC提供了一个统一的方法来处理这些异步行为包括网络操作。



核心概念
RACSignal

RACSubscriber