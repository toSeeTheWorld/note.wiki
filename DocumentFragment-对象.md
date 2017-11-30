[DocumentFragment 对象 - w3cSchool](http://www.w3school.com.cn/xmldom/dom_documentfragment.asp)  
  
下面的方法2效率会比方法1快很多  

```
// 方法1
var timer1 = new Date();

for(var i = 0; i < 10000; i++) {
  var op = document.createElement("P");
  var oText = document.createTextNode("test1");
  op.appendChild(oText);
  document.body.appendChild(op);
}

var timer2 = new Date();
console.log("方法一用时：" + (timer2.getTime() - timer1.getTime()));

// 方法2
var timer3 = new Date();
var oFrag = document.createDocumentFragment();
for(var i = 0; i < 10000; i++)	{
  var op = document.createElement("P");
  var oText = document.createTextNode("test2");
  op.appendChild(oText);
  oFrag.appendChild(op);
}
document.body.appendChild(oFrag);

var timer4 = new Date();
console.log("方法二用时：" + (timer4.getTime() - timer3.getTime()));

```