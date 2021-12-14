### PHP文件上传类


```
require('ORG/Upload/Upload.class.php');
	
$up=new Upload();

$up->size=100000;

$up->path="Upload";

$up->type=array('image/jpeg','image/pjpeg','image/gif','text/plain');

$up->upload_limit();
```

upload_limit()方法是一个带限制条件的上传方法， size 表示文件大小上限 ，

path 表示上传目录，type 表示文件类型，可以是任何类型的文件，但一定要写

正确文件类型的正确表示法。

还有 1 个无任何限制的上传方法 upload()


```
require('ORG/Upload/Upload.class.php');
	
$up=new Upload();

$up->path="Upload";

$up->upload();
```
