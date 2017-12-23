### 淡入  
> <transition name="fadeIn">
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