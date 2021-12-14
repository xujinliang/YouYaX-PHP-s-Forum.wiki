### PHP分页类

使用方法

```

require('ORG/Page/Fenye.class.php');
	
$fenye=new Fenye($count,2);

$show=$fenye->show();//一维数组	

$sql=$fenye->listcon('sql查询语句');

$array_two=$this->select($sql);

$this->assign('show',$show)->assign('array2',$array2); //二维数组
```

其中$count 为总记录数，2 表示每页显示 2 条记录，可以自己设置显示几条。

show()方法返回分页的链接

listcon('sql查询语句')返回显示数据表下某一页的 sql 语句。