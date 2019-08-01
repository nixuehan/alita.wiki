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