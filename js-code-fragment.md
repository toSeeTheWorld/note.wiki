### 数据结构
* 数组
* 栈
* 队列
* 链表
* 集合：不允许值重复的顺序数据结构 -- 对应ES6 Set数据结构 [值，值]
* 字典（映射）：-- 对应ES6 Map数据结构 [键，值]  （Object只能是[字符串，值]）
* 散列表：字典的一种散列表实现方式
* 树
* 图

### 时间戳格式化
```
var time = new Date(1472461099000);
var y = time.getFullYear();//年
var m = time.getMonth() + 1;//月
var d = time.getDate();//日
var h = time.getHours();//时
var mm = time.getMinutes();//分
var s = time.getSeconds();//秒
console.log(y+"-"+m+"-"+d+" "+h+":"+mm+":"+s)
```  
### 强制类型转换
```
var bool = !!"c";
console.log(typeof bool); // boolean

var num = +"1234";
console.log(typeof num); // number

var str = ""+ 1234;
console.log(typeof str); // string
```
### 强制类型转换(Util.js)
```
const Util = {
  superCopy: obj => {
    return JSON.parse(JSON.stringify(obj))
  }
}
export default Util
```