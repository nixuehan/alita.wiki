```
<?php

//插入
$this->db()->table('test')->insert([
   'a' => 2
]);

//更新
$this->db()->table('test')->where('abc = ?',[3])->update([
    'a' => 2
]);

//查一条记录
$this->db()->table('test')->where('abc = ?',[4])->first();

// and 条件
$this->db()->table('test')->where('abc = ?',[4])->and('cde = ?',[6])->first();

// or 条件
$this->db()->table('test')->where('abc = ?',[4])->or('cde = ?',[6])->first();

// in 条件
$this->db()->table('test')->in('a',[3,4,5])->first();

// notin
$this->db()->table('test')->notin('a',[3,4,5])->first();

//删除
$this->db()->table('test')->where('a = ?',[3])->delete();

//查找多条记录
$this->db()->table('test')->where('abc = ?',[4])->find();

//倒序
$this->db()->table('test')->where('abc = ?',[4])->desc('a')->find();

//正序
$this->db()->table('test')->where('abc = ?',[4])->asc('a')->find();

//limit 限制条数
$this->db()->table('test')->where('abc = ?',[4])->asc('a')->limit(0,2)->find();

//group
$this->db()->table('test')->where('abc = ?',[4])->group('a')->find();

//left join
$this->db()->table('test')
    ->leftJoin('test1 a','test2 b','a.x = b.y')
    ->where('a.id = ?',[6])->find();

//raw 获取 原始db对象
$this->db()->raw();
```