## MVVM与MVC的区别

View与Model：
* View很简单，就是用户看到的视图
* Model同样很简单，一般就是本地数据和数据库中的数据

基本上，我们写产品就是通过接口从数据库中获取读取数据，然后将数据经过处理展现到用户看到的视图上，当然我们还可以从视图上读取用户的输入，然后又将用户的输入通过接口写入到数据库中，但是，如何将数据展示到视图上，然后又如何将用户的输入写入到数据库中，不同人就产生了不同的看法，从此出现了很多种架构设计

传统的MVC架构通常是使用控制器更新模型，视图从模型中获取数据去渲染，当用户有输入时，会通过控制器去更新模型，并且通知视图进行更新

![](https://user-gold-cdn.xitu.io/2018/12/20/167cad938817eb7e?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

但是MVC有一个巨大的缺陷就是控制器承担的责任太大了，随着项目愈加复杂，控制器中的代码会越来越臃肿，导致出现不利于维护的情况

在MVVM中，引入了ViewModel的概念，ViewModel只关系数据和业务处理，不关心View如何处理数据，这种情况下，View和Model都可以独立出来，任何一方也改变不了也不一定需要改变另一方，并且可以将一些可用的逻辑放在一个ViewModel中，让多个View复用这个ViewModel

![](https://user-gold-cdn.xitu.io/2018/12/21/167ced454926a458?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

以Vue来举例，ViewModel就是组件的实例，View就是模板，Model在引入Vuex的情况下是完全可以和组件分离的

除了以上三个部分，其实MVVM中还引入了一个隐式的Binder层，实现了View和ViewModel的绑定

![](https://user-gold-cdn.xitu.io/2018/12/21/167cf01bd8430243?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

对于MVVM来说，其实最重要的不是通过双向绑定或者其它方式将View与ViewModel绑定起来，而是通过ViewModel将视图中的状态和用户行为分离出一个抽象，这才是MVVM的精髓
