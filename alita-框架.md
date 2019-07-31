## 快速启动 alita

首先项目根目录 composer 来安装 Alita 框架

```composer require nixuehan/alita```

然后在项目根目录写下面这段代码：

main.php

```
<?php
use Alita\Request;
use Alita\Response;

require (__DIR__ . "/vendor/autoload.php");

$app = new Alita\App();

$app->GET("#^/ping$#",function (Request $request,Response $response) {
    return "就那么简单的启动了";
});

$app->Run();


```
在控制台运行
`php main.php`

输出如下：

```Alita Server Alpha.0.0.4 Started ....```


swoole 默认监听 本地地址的9521端口

然后我们请求下
```
yehuiming$ curl http://127.0.0.1:9521/ping
就那么简单的启动了
```

带参数
```
$app->GET("#^/ping/(\d+)$#",function (Request $request,Response $response,$id) {
    return $id;
//    return "就那么简单的启动了";
});
```

GET() 里面是我们的正则公式 (不懂正则的，赶紧去学下，不会很复杂）, 利用正则分组分配 (\d+) 来捕获我们需要的URL上的参数，然后通过 匿名函数 参数 $id 来进行获取

```
yehuiming$ curl http://127.0.0.1:9521/ping/999
999
```

那 post delete put patch 等同理

```
$app->POST("#^/ping$#",function (Request $request,Response $response) {


});

$app->PATCH("#^/ping$#",function (Request $request,Response $response) {


});

$app->PUT("#^/ping$#",function (Request $request,Response $response) {


});

$app->DELETE("#^/ping$#",function (Request $request,Response $response) {


});
```

Request 代表 HTTP请求对象
Response 代表 HTTP输出对象

这两个对象包含了我们很多常用的方法.... 

### 常用操作

```$request->server()  //返回 $_SERVER```
```$request->server('path_info') //返回 $_SERVER['path_info']```


```$request->input()  //返回 $_GET + $_POST```
```$_request->input('id',0)  // 0 是默认值```  


```$response->abort('中断输出')```

```$response->end('正常输出');```

```$response->json(['a'=>33]); //输出json```

```$response->redirect("http://www.baidu.com"); //默认是302```

```$response->redirect("http://www.baidu.com",301); //301跳转```


## $_GET  $_POST


比如  curl http://127.0.0.1/ping?id=6666

```
$app->GET("#^/ping$#",function (Request $request,Response $response) {

    return $request->input('id',0);
//    return "就那么简单的启动了";
});
```

$_GET 和 $_POST 统一使用 $request->input 来获取


## alita服务设置

可参考swoole文档

[swoole 的 server 参数解释](https://wiki.swoole.com/wiki/page/14.html)

[swoole 的 server 参数解释](https://wiki.swoole.com/wiki/page/13.html)
```
$app = new Alita\App([
    'project_root' => __DIR__, // * 设置项目根目录。

    // 下面的swoole 请参照 swoole 的详细介绍
    'server' => [
        'host' => '', 
        'port' => 9521,
        'daemonize'             => false,
        'dispatch_mode'         => 3,
    ]
]);

//一些启动初始化工作 可以在这里做，看自己业务需求，不是必须的
$app->startInitialize(function () {
    //启动初始化
    date_default_timezone_set("Asia/Shanghai");
});

```

对于大一点的项目。
可能我们需要定制的东西就稍微多一点了，比如 控制器、业务模型等 都需要独立到其他目录去

## 控制器和业务模型

项目目录
----Application
--------Controllers
--------Models
--------Route
----vendor
----main.php
