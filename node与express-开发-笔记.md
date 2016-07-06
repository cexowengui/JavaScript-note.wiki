### 请求对象
req是http.IncomingMessage函数构造的对象：  
req.params:

req.param(name):

req.query: get请求对象的键值对

req.body：post请求对象内容，假设表单的input的name=username,则req.body.username是表单输入内容。

req.route:路由信息

req.cookies/req.singnedCookies：一个对象，后面有讲解

req.headers；这个是node添加的，express没有任何修改

req.ip，req.path,req.host

req.xhr 一个简便属性,如果请求由 Ajax 发起将会返回 true。

req.protocol用于标识请求的协议(http 或 https)。

req.secure 一个简便属性,如果连接是安全的,将返回 true。等同于 req.protocol==='https'。

###响应对象
```
 res.status(code)  
 res.set(name,value)    
 res.cookie(name,vaue,[options]),res.clearCookie(name,[options])  
 res.redirect([status],url)  
 res.send(body),res.send(status,body)
 res.json(json),res.json(status,json)
 res.jsonp(json),req.jsonp(status,json)
 res.type(type)//==res.set('Content-Type','type'),
 res.sendFile(path,[option],[callback])
 res.locals //是一个对象,包含用于渲染视图的默认上下文
 res.render(view,[locals],callback)


```



### 表单
表单提交后的重定向使用303，这是http1.1定义的，用于替换302重定向。  
表单提交最重要的input的name属性，id属性时给前端使用的。  

get提交内容在req.query对象中；   
post提交的内容需要引入中间件解析（body-parser）,使用：app.use(require('body-parser')());，提交内容在req.body中  

表单一般有隐藏表单<input type="hidden" name="_csrf" value="{{csrf}}">，作为跨域攻击防御，在渲染页面时记得提供这个表单， { csrf: 'CSRF token goes here' }然后将这个返回，进行跨域校验：req.body._csrf

使用ajax：Express 提供了两个方便的属性:req.xhr 和 req.accepts

```javascript
app.post('/process', function(req, res){
  if(req.xhr || req.accepts('json,html')==='json'){
  // 如果发生错误,应该发送 { error: 'error description' }
  res.send({ success: true });
  } else {
  // 如果发生错误,应该重定向到错误页面
  res.redirect(303, '/thank-you');
  }
});
```

文件上传：Formidable中间件，form属性修改为：enctype="multipart/form-data" ，还可以增加accept属性指定接受文件类型。  文件保存一般使用云服务更容易扩展。

### cookie session

cookie 不是魔法。当服务器希望客户端保存一个 cookie 时,它会发送一个响应头 Set-Cookie,其中包含名称 / 值对。当客户端向服务器发送含有 cookie的请求时,它会发送多个请求头 Cookie,其中包含这些 cookie 的值。
将你的cookie秘钥放在私有位置

```
module.exports = {
cookieSecret: ' 把你的 cookie 秘钥放在这里 ',//.gitignore
};
//使用
var credentials = require('./credentials.js');
app.use(require('cookie-parser')(credentials.cookieSecret));

//设置cookie
res.cookie('monster', 'nom nom');
//签名版，第三个参数的其他属性包括maxAge，path，secure，httpOnly，domain
res.cookie('signed_monster', 'nom nom', { signed: true });

//接收cookie，注意签名版的cookie属性对象
var monster = req.cookies.monster;
var signedMonster = req.signedCookies.monster;
//remove cookie
res.clearCookie('monster');


```

session可以基于cookie，但是不推荐，将session放在服务器端更安全。
```
app.use(require('cookie-parser')(credentials.cookieSecret));
app.use(require('express-session')());
//require('express-session')()接收参数对象：key，store（默认为一个 MemoryStore 的实例），cookie。

//session全部时绑定在req上的，response没有session的概念。
req.session.userName = 'Anonymous';
var colorScheme = req.session.colorScheme || 'dark';

req.session.userName = null;// 这会将 'userName' 设为 null但不会移除它
delete req.session.colorScheme; // 这会移除 'colorScheme'
req.session.destroy();

//使用session的简单例子：
router.get('/', function (req, res) {
  var session = req.session
  session.count = session.count || 0
  var n = session.count++ //内存会话，刷新页面将会看到count的增加

  res.render('index', { title: 'pug sample' ,sessionId: session.id,count: n},
    function (err, html) {
      if (err) console.log(err)
      else res.send(html)
    })

})
```


### 测试 grunt集成
### MVC

持久化模型  
视图模型  
控制器和路由器的区别  


### 认证

###

