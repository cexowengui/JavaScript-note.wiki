#### html中的dom节点模型

理解：元素节点，属性节点，文本节点

创建的方法名有点怪异：
创建一个元素节点是document.createElement,  创建一个文本节点是createTextNode。 

使用innerHTML是无格式的文本。

`<p>Hello world!</p>`
文本节点 "Hello world!" 的父节点是` <p> `节点

#### dom事件流

两种方式 capture vs bubbling。

[dom-event-architecture](https://www.w3.org/TR/DOM-Level-3-Events/#dom-event-architecture)

jquery总是在冒泡阶段注册事件-最具体的元素会先获得相响应事件的机会。冒泡会导致事件传播，出现各种问题。e.g. mouseover mouseout，在下面的一个html结构中给div绑定一个mouseout事件，那么当鼠标从div上面离开时，事件正确响应，如果从a上面离开，也会触发mouseout事件，这个事件会冒泡到div并被事件函数响应。这不是我们所希望的。jquery提供mouseenter mouseleave事件，代替这两个。
[api.jquery.com/mouseover/](http://api.jquery.com/mouseover/)

```
<div>
    <span>
        <a>
```


#### 事件对象

假设有一个html结构：
```
<div id='switcher'>
    <button id='btn-large'>
```
我们给div注册一个点击收起div的toggleClass事件函数，给button注册一个点击放大字体的事件函数，由于事件冒泡，点击button实际也会触发toggleClass事件函数。为了避免这个情况，需要事件对象，----事件对象时鼠标指针下面最具体的dom元素，其target属性保存的是事件具体dom对象。

为function中传入一个参数event，表示dom事件对象。利用`event.target == this` 判断是不是div被点击了：

```

$(document).ready(function() {
  $('#switcher').click(function(event) {
    if (event.target == this) {
      $('#switcher button').toggleClass('hidden');
    }
  });
});
```

更好的方法时阻止事件传播：单击button后的响应函数在完成任务后增加一个event.stopPropagation()阻止传播的命令，这样就不会冒泡了：

```
$('#switcher button').click(function(event) {
    //response code
    event.stopPropagation();//阻止事件传播
  });
```

#### 事件委托
