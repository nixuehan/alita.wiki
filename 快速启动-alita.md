首先项目根目录 composer 来安装 Alita 框架

composer require nixuehan/alita

然后在项目根目录写下面这段代码：

main.php

<?php
use Alita\Request;
use Alita\Response;

require (__DIR__ . "/vendor/autoload.php");

$app = new Alita\App();

$app->GET("#^/ping$#",function (Request $request,Response $response) {
    return "就那么简单的启动了";
});

$app->Run();


在控制台运行 php main.php

输出如下：

Alita Server Alpha.0.0.4 Started ....

swoole 默认监听 本地地址的9521端口

然后我们请求下

yehuiming$ curl http://127.0.0.1:9521/ping
就那么简单的启动了
带参数

$app->GET("#^/ping/(\d+)$#",function (Request $request,Response $response,$id) {
    return $id;
//    return "就那么简单的启动了";
});
GET() 里面是我们的正则公式 (不懂正则的，赶紧去学下，不会很复杂）, 利用正则分组分配 (\d+) 来捕获我们需要的URL上的参数，然后通过 匿名函数 参数 $id 来进行获取

yehuiming$ curl http://127.0.0.1:9521/ping/999
999
那 post delete put patch 等同理

$app->POST("#^/ping$#",function (Request $request,Response $response) {


});

$app->PATCH("#^/ping$#",function (Request $request,Response $response) {


});

$app->PUT("#^/ping$#",function (Request $request,Response $response) {


});

$app->DELETE("#^/ping$#",function (Request $request,Response $response) {


});
Request 代表 HTTP请求对象 Response 代表 HTTP输出对象

这两个对象包含了我们很多常用的方法....

常用操作
$request->server() //返回 $_SERVER $request->server('path_info') //返回 $_SERVER['path_info']

$request->input() //返回 $_GET + $_POST $_request->input('id',0) // 0 是默认值

$response->abort('中断输出')

$response->end('正常输出');

$response->json(['a'=>33]); //输出json

$response->redirect("http://www.baidu.com"); //默认是302

$response->redirect("http://www.baidu.com",301); //301跳转

return ['a' => 1,'b' => 2]; //直接return 数组 那么会自动转成json输出

