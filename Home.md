Welcome to the releases wiki!

这是我写的一个jquery的小插件 。  我们公司内部经常要求做一个可以输入的select框。于是我就写了这样一个jquery插件 。

导入：
```
   <script src="jquery.min.js"></script>
   <script src="select_gt.js"></script>
```

使用:
```
<input id="selectContainer"/>
<script>
var domID = 'selectContainer';			
$('#' + domID).selectGt([{
	label: '1',
	value: '1'
}, {
	label: '2',
	value: '2'
}]);

</script>
```