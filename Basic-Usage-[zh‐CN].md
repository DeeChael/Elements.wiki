本节将会讲诉一些基础的用法

首先我们需要获取ElementService，通过ElementService对象可以进行关于本插件的所有操作。
```kotlin
val service = ElmenetService.getService()
```
![image](https://github.com/DeeChael/Elements/assets/63186003/bf6a3f61-5f6a-4fb6-a725-05d2416a1c37)
ElementService中的方法如上所示。

带ElementType的方法是跟元素类型相关的操作
- hasElementType判断是否有对应id的元素类型被注册
- getElementType通过id获取元素类型
- getElementTypes获取所有已被注册的元素类型
- registerElementType注册元素类型

带ElementReaction的方法是跟元素反应相关的操作
- hasElementReaction判断是否有对应id的元素反应被注册
- getElementReaction通过id获取元素反应
- getElementReactions获取所有已被注册的元素反应
- getElementReactionsWithFormerType根据元素反应的前一个元素获取已注册的元素反应
- registerElementReaction注册元素反应

因为其他的内容都很容易理解，所以我们只讲解register的两个方法

注册元素类型
```kotlin
val newElementType = service.registerElementType(
    "pyro",
    Color(236, 73, 35),
    true,
    true,
    false
) { source, sufferer ->
    sufferer.fireTicks = (source.getElementGauge().toDouble() * 60).toInt()
}
```
我们来一个个看参数：
- 第一个，字符串，是元素类型的id，不能重复
- 第二个，java.awt.Color，是元素类型的颜色，用于标识使用
- 第三个，布尔值，设置这个元素是否可以附着
- 第四个，布尔值，设置这个元素是否可以发生反应
- 第五个，布尔值，设置它是否是某个反应产生的副反应标记元素而非一个正常元素
- 第六个，net.deechael.elements.api.application.ApplicationTrigger，由于kotlin的简化功能所以没有放在参数里，请不要理解错误代码，会在生物被附着该元素后触发