### PHP验证码类

使用方法


```
public function verify()
	
{

require('ORG/Code/Code.class.php');

$code=new Code(4); //参数表示生成几位验证码，默认为 4

$code->build();

}
build()方法输出验证码。
```


再模板中的调用,例如


```
<img src="__ΑΡΡ__/Index/verify" onclick="this.src='__ΑΡΡ__/Index/verify/?r='+Math.random();">
在方法中的验证

if('提交的参数'!=$_SESSION['verify'])
{
    ......
}
$_SESSION['verify'] 用于存储验证码的 session 变量，属于系统变量
```

注意：为了能更好的显示验证码

文件格式最好设置成 UTF8 格式，去掉 BOM 信息。

判断验证码的方法中，最好加上

`header("Content-type: text/html; charset=utf-8");`

防止出现乱码。