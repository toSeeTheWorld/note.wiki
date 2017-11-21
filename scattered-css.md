### 单行文字省略号  
```
overflow: hidden;
text-overflow:ellipsis;
white-space: nowrap;
```  

### 移动端两行文字省略号
```
overflow:hidden;
	text-overflow: ellipsis;
	word-break:break-all;
	word-wrap:break-word;
	-webkit-line-clamp: 2;
	display: -webkit-box;
	-webkit-box-orient: vertical;
					box-orient: vertical;
	-webkit-box-pack: center;
					box-pack: center;
	-webkit-box-align:center;
					box-align:center;
```