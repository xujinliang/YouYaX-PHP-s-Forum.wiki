### PHP二维数组的排序

使用如下函数


```
//用于二维数组排序
	
function array_sort($arr,$field,$by=SORT_ASC) {  
       
   foreach($arr as $v) {  
   
   	$r[] = $v[$field];  
   	
   }
   
  array_multisort($r,$by,$arr);  
  
   return $arr;  
   
}
```
