### CSS箭头
```
content: " ";
display: inline-block;
height: 6px;
width: 6px;
border-width: 2px 2px 0 0;
border-color: #c8c8cd;
border-style: solid;
-webkit-transform: matrix(.71,.71,-.71,.71,0,0);
transform: matrix(.71,.71,-.71,.71,0,0);
position: relative;
top: -2px;
position: absolute;
top: 50%;
margin-top: -4px;
right: 2px;
```

### 单行文字超出省略号  
```
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;
```  

### 移动端两行文字超出省略号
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

### inline-block造成的3px间隔问题
```
方法1：父容器加font-size:0;

方法2：子容器加display:block;
```

### 清除浮动
```
.clearfix:after {
  content: '';
  display: table;
  visibility: hidden;
  clear: both;
}
```

### 透明度
```
opacity: .8;
filter:  alpha(opacity=80);
```

### 手机端a标签点击变蓝色问题&&Safari点击区阴影问题
```
-webkit-tap-highlight-color:rgba(0,0,0,0);  把它透明了
```

### input框聚焦后默认蓝色边框问题
```
outline: none;
```

### 阴影
```
.shadow{ box-shadow: 0 0 3px #000;}
```

### 兼容ios下iframe无法内滚问题
```
-webkit-overflow-scrolling: touch;
overflow: auto;
```

### 修改placeholder样式
```
input::-webkit-input-placeholder {
　　color:#999;font-size:14px;
}
input:-moz-placeholder {
　　color:#999;font-size:14px;
}
input::-moz-placeholder {
　　color:#999;font-size:14px;
}
input:-ms-input-placeholder {
　　color:#999;font-size:14px;
}
```

### content 与 :before 及 :after 配合，插入生成内容
```
.selector:empty:after {
    content: attr(placeholder);
    color: #a9a9a9;
    line-height: 4.6rem;
}
Example:
<style>
.input:empty::before{  
    color:lightgrey;  
    content:attr(placeholder);  
}
</style>
<div class="input" contenteditable placeholder="请输入文字"></div>  
```

### 只有webkit核心浏览器的chrome、safari识别的CSS hack
```
@media screen and (-webkit-min-device-pixel-ratio:0) {
    /* Webkit内核兼容CSS */
}
```

### 媒体查询
```
/*屏幕宽度在小于1280之间*/
@media screen and (max-width: 1281px) {

}

/*屏幕宽度在1280和1536之间*/
@media screen and (min-width: 1281px) and (max-width:1537px) {

}

/*屏幕宽度在1536和1792之间*/
@media screen and (min-width: 1537px) and (max-width:1793px) {

}

/*屏幕宽度在1792和2048之间*/
@media screen and (min-width: 1793px) and (max-width:2049px) {

}

/*屏幕宽度大于等于2048*/
@media screen and (min-width: 2049px) {

}
```