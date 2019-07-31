首先项目根目录 composer 来安装 Alita 框架

`composer require nixuehan/alita`

然后在项目根目录写下面这段代码：

main.php

`<?php
use Alita\Request;
use Alita\Response;

require (__DIR__ . "/vendor/autoload.php");

$app = new Alita\App();

//定义了一个 get 方法
$app->GET("#^/ping$#",function (Request $request,Response $response) {
        return "就那么简单的启动了";
});

$app->Run();
`
在控制台运行
`php main.php`

输出如下：
`
root@ec65ab54b6bb:/workdir/test# php mini.php 

   .--,       .--,
  ( (  \.---./  ) )
   '.__/o   o\__.'
      {=  ^  =}
       >  -  <
      /       \
     //       \
    //|   .   |\
    "'\       /'"_.-~^`'-.
       \  _  /--'         `
     ___)( )(___
    (((__) (__)))    山穷水尽疑无路 柳暗花明又一村

Alita Server Alpha.0.0.4 Started ....
`


