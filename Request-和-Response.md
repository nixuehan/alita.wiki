## $_GET  $_POST

Request 代表 HTTP请求对象
Response 代表 HTTP输出对象

这两个对象包含了我们很多常用的方法.... 

```$request->server()  //返回 $_SERVER```
```$request->server('path_info') //返回 $_SERVER['path_info']```


```$request->input()  //返回 $_GET + $_POST```
```$_request->input('id',0)  // 0 是默认值```  


```$response->abort('中断输出')```

```$response->end('正常输出');```

```$response->json(['a'=>33]); //输出json```

```$response->redirect("http://www.baidu.com"); //默认是302```

```$response->redirect("http://www.baidu.com",301); //301跳转```

```return ['a' => 1,'b' => 2]; //直接return 数组  那么会自动转成json输出```


比如  curl http://127.0.0.1/ping?id=6666

```
$app->GET("#^/ping$#",function (Request $request,Response $response) {

    return $request->input('id',0);
//    return "就那么简单的启动了";
});
```

$_GET 和 $_POST 统一使用 $request->input 来获取