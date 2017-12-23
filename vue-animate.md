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