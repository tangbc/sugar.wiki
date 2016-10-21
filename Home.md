## Q & A

* ***Q:*** `sugar.js` 是做什么用的？
> ***A:*** 是一个用于开发前端模块化 UI 组件的轻量级 JavaScript MVVM 库/框架。

* ***Q:*** `sugar.js` 与同类框架有什么不同？
> ***A:*** 独立分离了组件系统和 MVVM 指令系统，方便按需移植到所需开发业务中。

* ***Q:*** `sugar.js` 是个轮子吗？
> ***A:*** 是！是一个比较完整实现的轮子，指令系统 Vue 风格，已经有在生产环境中使用。


## 特点

* 体积轻量 API 简单

* 模块化/组件化前端工程

* 视图组件可复用、可继承，方便开发和维护

* 视图组件支持消息通信、组件嵌套、MVVM 和模板布局


## 引用方式

CMD
```javascript
var Sugar = require('path/to/sugar.min');
var MVVM = require('path/to/mvvm.min');
```

AMD
```javascript
require([
	'path/to/sugar.min',
	'path/to/mvvm.min'
], function (sugar, MVVM) {
   //
});
```

Global
```html
<script type="text/javascript" src="path/to/sugar.min.js"></script>
<script type="text/javascript" src="path/to/mvvm.min.js"></script>
<script type="text/javascript">
  var Component = Sugar.Component;
  var vm = new MVVM({/*...*/});
</script>
```


## 兼容性

不支持 IE8 及以下 (用了 `Object.defineProperty `和 `Object.create` 等较多 ES5 特性)


## 预览地址

jsfiddle:

* [mvvm](https://jsfiddle.net/tangbc/t4b9r4np/15/)
* [sugar](https://jsfiddle.net/tangbc/may7jzb4/7/)
