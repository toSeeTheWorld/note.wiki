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