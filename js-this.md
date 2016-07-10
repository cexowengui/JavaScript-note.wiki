###in global context

如果没有在任何函数中，this表示全局对象，在浏览器中全局对象是window，非浏览器中this是document。
注意下面代码：
```
this.x = 9; 
var module = {
  x: 81,
  getX: function() { return this.x; }
};

module.getX(); // 81

var retrieveX = module.getX;
retrieveX();   
// returns 9 - The function gets invoked at the global scope
```

### 在函数中
在函数中，this是根据调用时的上下文的，而不是由函数定义时决定的；
```
#####直接调用函数 func();那么this表示全局对象，'window' in browser，'undefined' in strict mode.

#####通过对象调用函数，this表示该对象。

#####通过函数的call,apply调用，this是传入的第一个实参；

#####通过new func()调用，this是新创建的对象。

#####通过bind创建的新函数，bind()函数的第一个参数就是指定this，返回的函数以后无论怎么调用，this都是固定的。

#####箭头函数中的this:

```

###原型
instanceof 运算符可以用来判断某个构造函数的prototype属性是否存在另外一个要检测对象的原型链上。

A instanceof B，判断B的prototype属性是否在A的原型链上。

`obj.[[Prototype]]`对象是原型对象，这个property不能直接访问，主流浏览器提供__proto__访问该property（属性），不建议使用__proto__，es6提供Object.getPrototypeOf()和Object.setPrototypeOf()访问[[Prototype]]。



__proto__属性是任何对象都有，通过这个访问原型对象`[[Prototype]]`。
构造函数对象还有一个prototype属性，注意，普通对象是没有的（undefined），只有函数才有。这个属性的所有内容都会继承给函数创建的对象。假设有个构造函数A,当使用new 调用构造函数时，创建的对象a,内部实际有：
```
a.__proto__ =A.prototype;
a.prototype = undefined;
//A的__proto__指向哪里？
A.__proto__ ===Function.prototype //true
//那Function.__proto__指向哪里？
console.log(Function.__proto__ === Function.prototype)//true
console.log(Function instanceof Object)//true ???
console.log(Object instanceof Function)//true
//最神奇的是：
console.log(Object.__proto__ === Function.prototype)//true
console.log(Object.__proto__)//[Function]
console.log(Object.prototype)//{}

//看起来似乎一切来源于Function，连Function自身也是Function。
```

>Prototype is a property belonging only to functions. Used in case the function happens to be used as a constructor. You assign properties to a constructor's prototype if you would like them to be inherited by its instances; rather than directly assigned, which saves memory. The `__proto__ `property is something all objects have including constructors. This is the property which is actually used by the JavaScript engine for inheritance. According to ECMA specifications it is suppose to be a hidden property, though most vendors allow it to be accessed and modified anyway.



除非不得已，最好不要修改js自带类型的prototype属性，例如Object，Date这些构造函数的prototype。


