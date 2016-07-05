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


