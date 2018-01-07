### 库
[vue-animate](https://github.com/haydenbbickerton/vue-animate)  
### 淡入  
> \<transition name="fadeIn">\</transition>
```
.fadeIn-enter-active {
  transition: opacity .8s
}
.fadeIn-enter, .fadeIn-leave-to {
  opacity: 0
}
.fadeIn-leave-active {
	display: none;
}
```
### 淡入淡出
> \<transition name="fade">\</transition>
```
.fade-enter-active, .fade-leave-active {
  transition: opacity .5s
}
.fade-enter, .fade-leave-to /* .fade-leave-active in below version 2.1.8 */ {
  opacity: 0
}
```